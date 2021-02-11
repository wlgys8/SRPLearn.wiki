# 加入平行光

为了支持平行光，我们需要将平行光的相关参数传递到Shader之中。
在摄像机对场景进行裁剪后得到的CullingResults中，我们可以拿到可见的灯光信息，即visibleLights。
下面从visibleLights中提取主灯光信息:

```csharp
public void SetupShaderLightingParams(ScriptableRenderContext context, ref CullingResults cullingResults){
    var visibleLights = cullingResults.visibleLights;
    var mainLightIndex = GetMainLightIndex(visibleLights);
    if(mainLightIndex >= 0){
        var mainLight = visibleLights[mainLightIndex];
        var forward = - (Vector4)mainLight.light.gameObject.transform.forward; 
        //设置主灯光方向
        Shader.SetGlobalVector(ShaderProperties.MainLightDirection,forward);
        //设置主灯光颜色
        Shader.SetGlobalColor(ShaderProperties.MainLightColor,mainLight.finalColor);
    }else{
        Shader.SetGlobalColor(ShaderProperties.MainLightColor,new Color(0,0,0,0));
    }
}

```

主灯光的获取策略如下:

- 遍历所有类型为Directional的灯光
- 按照LightRenderMode优先级排序 ForcePixel > Auto, ForceVertex类型暂不考虑
- LightRenderMode相同，则按照intensity(强度)优先级排序。

ShaderProperties定义如下:
```csharp
public class ShaderProperties{

    public static int MainLightDirection = Shader.PropertyToID("_XMainLightDirection");
    public static int MainLightColor = Shader.PropertyToID("_XMainLightColor");
}
```

然后在摄像机Culling完成之后，初始化灯光数据

```csharp
_lightConfigurator.SetupShaderLightingParams(context,ref cullingResults);
```

这样我们在Shader中就得到了全局的两个变量:

```hlsl
//主灯光方向
float4 _XMainLightDirection;
//主灯光颜色
half4 _XMainLightColor;
```


我们将其定义在`ShaderLibrary/Light.hlsl`中。


为了使用平行光，我们创建自己的`BlinnPongSpecular.shader`，来实现一个[BlinnPong光照模型](https://en.wikipedia.org/wiki/Blinn%E2%80%93Phong_reflection_model)的Shader。
其中关键部分代码:

```hlsl
//BlinnPong光照模型
half4 BlinnPongLight(float3 positionWS,float3 normalWS,float shininess,half4 diffuseColor,half4 specularColor){
    float3 viewDir = normalize( _WorldSpaceCameraPos - positionWS);
    return _XAmbientColor + LambertDiffuse(normalWS) * diffuseColor + BlinnPhongSpecular(viewDir,normalWS,shininess) * specularColor; 
}
```

_XAmbientColor是环境光，我们参照平行光的方式，从管线中传递到Shader里。

Lambert漫反射实现:
```hlsl
half4 LambertDiffuse(float3 normal){
    return max(0,dot(normal,_XMainLightDirection.xyz)) * _XMainLightColor;
}
```

BlinnPong高光部分:
```hlsl
half4 BlinnPhongSpecular(float3 viewDir,float3 normal,float shininess){
    float3 halfDir = normalize((viewDir  + _XMainLightDirection));
    float nh = max(0,dot(halfDir,normal));
    return pow(nh,shininess) * _XMainLightColor;
}
```

效果:

<img src=".imgs/hello/BlinnPong-Directional.jpeg">

为SRP写shader的时候有几个注意点:
- 一个是SRP Batcher - [传送门 - 官方文档](https://docs.unity3d.com/Manual/SRPBatcher.html)
- 为了使用SRP Batcher，相关的变量需要用CBUFFER组织起来 - [传送门 - 什么是CBuffer](https://github.com/wlgys8/URPLearn/wiki/CBuffer)
- 为了使CBUFFER关键字生效，shader中要加入`#pragma enable_cbuffer`
