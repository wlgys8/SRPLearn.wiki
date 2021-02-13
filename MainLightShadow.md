# 主灯光阴影

[传送门 - 理论参考: Shadow Mapping ](https://learnopengl.com/Advanced-Lighting/Shadows/Shadow-Mapping)

平行光阴影的本质是:

- Shadow Caster: 从平行光的角度，以正交摄像机绘制场景，得到一张深度图，作为ShadowMapTexture
- Shadow Receiver: 从摄像机绘制场景，在Fragment里，将每个像素的世界坐标，转换到灯光NDC空间，与ShadowMapTexture采样做比较。从而得出像素是否在阴影区域。

下面使用SRP来实现平行光阴影。


# Shadow Caster

`ScriptableRenderContext`和`CullingResults`有几个封装好的接口可以供我们实现这个功能:

- CullingResults.GetShadowCasterBounds - 根据摄像机视锥裁剪结果，对指定灯光，估算其投影范围(Bounds)。
- CullingResults.ComputeDirectionalShadowMatricesAndCullingPrimitives - 可以用来生成灯光的相关坐标变换矩阵
- ScriptableRenderContext.DrawShadows - 绘制灯光投影图(ShadowMapTexture)

这几个接口，已经帮我们简化了很多前期工作了。


下面是投影贴图绘制的一些关键代码:

首先检测灯光对场景是否有影响，没有的话直接返回

```csharp
//false表示该灯光对场景无影响
if(!cullingResults.GetShadowCasterBounds(lightData.mainLightIndex,out var lightBounds)){
    return;
}
```

计算灯光的view矩阵和project矩阵，这个地方cascade split相关的参数先不用管它。
注意`GetWorldToShadowMapSpaceMatrix`这个函数，它是根据view和proj矩阵，推导出世界空间到ShadowMap空间的变化矩阵。
```csharp
//get light matrixView,matrixProj,shadowSplitData
cullingResults.ComputeDirectionalShadowMatricesAndCullingPrimitives(lightData.mainLightIndex,0,1,
new Vector3(1,0,0),shadowMapResolution,lightComp.shadowNearPlane,out var matrixView,out var matrixProj,out var shadowSplitData);
var matrixWorldToShadowMapSpace = GetWorldToShadowMapSpaceMatrix(matrixProj,matrixView);
```

ShadowMap空间的坐标分布为xy范围从0~1,z范围从0~1。但是在反向深度的情况下，z返回从1~0。[传送门 - 什么是反向深度](https://zhuanlan.zhihu.com/p/254625827)



相关参数传递给Shader，这些参数供后续的Shader实现用

```csharp
//setup shader params
Shader.SetGlobalMatrix(ShaderProperties.MainLightMatrixWorldToShadowSpace,matrixWorldToShadowMapSpace);
Shader.SetGlobalVector(ShaderProperties.ShadowParams,new Vector4(lightComp.shadowBias,lightComp.shadowNormalBias,lightComp.shadowStrength,0));

 
```

ShaderProperties定义如下:
```csharp
public static class ShaderProperties{

public static readonly int MainLightMatrixWorldToShadowSpace = Shader.PropertyToID("_XMainLightMatrixWorldToShadowMap");

//x为depthBias,y为normalBias,z为shadowStrength
public static readonly int ShadowParams = Shader.PropertyToID("_ShadowParams");
}

```

生成ShadowMapTexture

```csharp
//生成ShadowMapTexture
_shadowMapHandler.AcquireRenderTextureIfNot(shadowMapResolution);

//设置投影相关参数
SetupShadowCasterView(context,shadowMapResolution,ref matrixView,ref matrixProj);

//绘制阴影
context.DrawShadows(ref shadowDrawSetting);
```

其中SetupShadowCasterView的实现，主要是完成了投影渲染相机的设置

```csharp
private void SetupShadowCasterView(ScriptableRenderContext context,int shadowMapResolution,ref Matrix4x4 matrixView,ref Matrix4x4 matrixProj){
    _commandBuffer.Clear();
    _commandBuffer.SetViewport(new Rect(0,0,shadowMapResolution,shadowMapResolution));
    //设置view&proj矩阵
    _commandBuffer.SetViewProjectionMatrices(matrixView,matrixProj);
    //设置渲染目标
    _commandBuffer.SetRenderTarget(_shadowMapHandler.renderTargetIdentifier,_shadowMapHandler.renderTargetIdentifier);
    //Clear贴图
    _commandBuffer.ClearRenderTarget(true,true,Color.black,1);
    context.ExecuteCommandBuffer(_commandBuffer);
}
```

context.DrawShadows会筛选场景中所有开启Shadow Caster的Renderer对象,且材质包含`"LightMode" = "ShadowCaster"`的Pass进行绘制。

这里我们将改造`BlinnPongSpecular.shader`,加入`ShadowCaster` Pass:

```hlsl
Pass
{
    Name "ShadowCaster"
    Tags{"LightMode" = "ShadowCaster"}

    ZWrite On
    ZTest LEqual
    ColorMask 0
    Cull Back

    HLSLPROGRAM

    #pragma vertex ShadowCasterVertex
    #pragma fragment ShadowCasterFragment

    ENDHLSL
}
```

其中`ShadowCasterVertex`和`ShadowCasterFragment`定义在`Shadow.hlsl`中:

```hlsl
struct ShadowCasterAttributes
{
    float4 positionOS   : POSITION;
};

struct ShadowCasterVaryings
{
    float4 positionCS   : SV_POSITION;
};

ShadowCasterVaryings ShadowCasterVertex(ShadowCasterAttributes input)
{
    ShadowCasterVaryings output;
    float4 positionCS = UnityObjectToClipPos(input.positionOS);
    output.positionCS = positionCS;
    return output;
}

half4 ShadowCasterFragment(ShadowCasterVaryings input) : SV_Target
{
    return 0;
}
```

我们使用这个ShadowCasterPass去渲染一遍场景后，可以在FrameDebugger里查看灯光角度生成的深度图:

<img src=".imgs/shadow/MainLight-DepthBuffer.jpeg" width="600px">


后面将在Shadow Receiver阶段，利用这张灯光深度图来计算场景阴影


# Shadow Receiver

阴影的接收，主要在Shader中实现。

首先使用一个函数，来计算阴影强度:

```hlsl
///检查世界坐标是否位于主灯光的阴影之中(0表示不在阴影中，大于0表示在阴影中,数值代表了阴影强度)
float GetMainLightShadowAtten(float3 positionWS,float3 normalWS){
    #if _RECEIVE_SHADOWS_OFF
        return 0;
    #else
        //使用_ShadowParams.y做法线bias
        float3 shadowMapPos = WorldToShadowMapPos(positionWS + normalWS * _ShadowParams.y);
        float depthToLight = shadowMapPos.z;
        float2 sampeUV = shadowMapPos.xy;
        float depth = UNITY_SAMPLE_TEX2D(_XMainShadowMap,sampeUV);

        //使用使用_ShadowParams.x做深度bias
        #if UNITY_REVERSED_Z
            // depthToLight < depth 表示在阴影之中
            return clamp(step(depthToLight + _ShadowParams.x,depth), 0,_ShadowParams.z);
        #else
            // depthToLight > depth表示在阴影之中
            return clamp(step(depth,depthToLight - _ShadowParams.x), 0,_ShadowParams.z);
        #endif
    #endif
}

```

在这个函数里:

- 我们定义了一个keyword: `_RECEIVE_SHADOWS_OFF` 来控制是否接受阴影
- 使用`WorldToShadowMapPos`函数,将世界坐标转换到ShadowMap空间,转换后xy表示shadowmap的uv,z表示深度
- 将shadowMapPos.z与_XMainShadowMap采样到的z做比较，来计算是否位于阴影中

注意到，函数里我们用到了depth bias和normal bias. 这是为了解决自阴影(self-shadowing)的问题。

关于自阴影的一些文章:

- 中文: https://blog.csdn.net/yaorongzhen123/article/details/100716897

- English: https://digitalrune.github.io/DigitalRune-Documentation/html/3f4d959e-9c98-4a97-8d85-7a73c26145d7.htm


然后修改BlinnPongSpecular.shader:

在DEFAULT Pass中加入shader_feature
```hlsl
#pragma shader_feature _RECEIVE_SHADOWS_OFF
```

在Properties中加入属性，来控制shader_feature的开关:

```hlsl
[Toggle(_RECEIVE_SHADOWS_OFF)] _RECEIVE_SHADOWS_OFF ("Receive Shadows Off?", Float) = 0

```

在Fragement中，将输出颜色与阴影强度做相乘:

```hlsl
return (1 - GetMainLightShadowAtten(positionWS,normalWS)) * color;

```

# 效果图

<img src=".imgs/shadow/MainLight-Shadow.jpeg">




# 问题

这时候，如果把摄像机的far clip plane调大，我们会发现阴影质量变得越来越差。 这是因为摄像机视野越远，阴影贴图的精度就会越低。 为了解决这个问题，通常要使用`Cascaded Shadow Mapping`技术.

参考文章:

http://ogldev.atspace.co.uk/www/tutorial49/tutorial49.html
