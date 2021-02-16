# 平行光阴影优化

前置阅读: [平行光阴影实现](https://github.com/wlgys8/SRPLearn/wiki/MainLightShadow)

在先前的平行光阴影实现方案中，随着摄像机视距增大，阴影的质量会急剧下降。

我们来对比观察ShadowMapTexture在不同的摄像机视距下呈现的样子:

视距10:

<img src=".imgs/shadow/LightDepth_10.jpeg" width=500> 

视距50:

<img src=".imgs/shadow/LightDepth_50.jpeg" width=500>

视距100:

<img src=".imgs/shadow/LightDepth_100.jpeg" width=500>

可以看出，随着视距增大，摄像机近处的东西，在ShadowMapTexture中所占据的有效比例越来越低。因而导致阴影的采样精度也急剧下降。为了解决这个问题，我们必须控制单张ShadowMapTexture的有效范围，不能让其随着摄像机视距无限的增大。

通常来说，我们对近处物体的阴影质量要求较高，而对远处物体的阴影质量要求较低。

从这个角度出发，我们首先来保障近处物体的阴影质量，而超出一定距离的远处物体，则不产生阴影。

# ShadowDistance限制

在SRP中，这个操作很简单，只要在场景裁剪那一步，配置一个shadowDistance:

```csharp

camera.TryGetCullingParameters( out var cullingParams);

cullingParams.shadowDistance = 100;

```

`shadowDistance = 100` 的意思是，我们强制按照100的距离来生成阴影映射贴图。否则的话，默认取的摄像机远裁剪平面距离。
实际上，我们可以再优化一下:
```csharp
cullingParams.shadowDistance = Mathf.Min(100,camera.farClipPlane - camera.nearClipPlane);

```

加上`shadowDistance`限制后，就会发现，在SceneView里已经可以出现阴影了。(因为SceneView的摄像机远裁剪面通常会到好几万，没限制shadowDistance的时候，是无法正常生成阴影的)

但是虽然阴影可以显示，然而效果却差强人意(从前面的ShadowMapTexture也能看出来，摄像机近处只占据了一小块)。
下面使用`Cascaded Shadow Mapping`技术进行优化。

# Cascaded Shadow Mapping

参考文章:

Unity官方文档:  

https://docs.unity3d.com/Manual/shadow-cascades.html

其他文章:

http://ogldev.atspace.co.uk/www/tutorial49/tutorial49.html

Cascaded Shadow Mapping本质是，针对不同距离，生成多张分辨率的ShadowMapTexture。例如在累计100米的视距范围内，分别按0~10、10~30、30~60、60~100生成4张1024的ShadowMapTexture。 也就是说，近距离使用高分辨率的阴影映射贴图，远距离使用低分辨率的阴影映射贴图。通常来说，我们会将这四张贴图并在一张大贴图上，形成Atlas。

下面使用SRP来实现，基于之前的代码进行改造。


首先看接口`CullingResults.ComputeDirectionalShadowMatricesAndCullingPrimitives` - [API文档传送](https://docs.unity3d.com/2019.1/Documentation/ScriptReference/Rendering.CullingResults.ComputeDirectionalShadowMatricesAndCullingPrimitives.html)

```csharp
public bool ComputeDirectionalShadowMatricesAndCullingPrimitives(int activeLightIndex, int splitIndex, int splitCount, Vector3 splitRatio, int shadowResolution, float shadowNearPlaneOffset, out Matrix4x4 viewMatrix, out Matrix4x4 projMatrix, out Rendering.ShadowSplitData shadowSplitData);
```

解释一下之前被我们忽视的split相关的几个参数:

- splitIndex 表示Casade的级别索引
- splitCount 表示当前最多几级Casade
- splitRatio Vector3类型,x,y,z分别代表了1、2、3级Casade针对视距的分割比例,剩余的(1 - x - y - z)表示4级Casade占据的比例。 所以x+y+z不能超过1.
- shadowSplitData 会返回一些额外的casade信息，例如每个Casade的CullingSpehere。

## 1. 绘制Casaded ShadowMap Texture

修改ShadowCasterPass.Execute函数:

```csharp
for(var i = 0; i < shadowSetting.casadeCount; i ++){

    var x = i % casadeAtlasGridSize;
    var y = i / casadeAtlasGridSize;

    //计算当前级别的级联阴影在Atlas上的偏移位置
    var offsetInAtlas = new Vector2(x * casadeResolution,y * casadeResolution);

    //get light matrixView,matrixProj,shadowSplitData
    cullingResults.ComputeDirectionalShadowMatricesAndCullingPrimitives(lightData.mainLightIndex,i,shadowSetting.casadeCount,
    casadeRatio,casadeResolution,lightComp.shadowNearPlane,out var matrixView,out var matrixProj,out var shadowSplitData);
    
    //generate ShadowDrawingSettings
    ShadowDrawingSettings shadowDrawSetting = new ShadowDrawingSettings(cullingResults,lightData.mainLightIndex);
    shadowDrawSetting.splitData = shadowSplitData;
    
    //设置Casade相关参数
    SetupShadowCasade(context,offsetInAtlas,casadeResolution,ref matrixView,ref matrixProj);

    //绘制阴影
    context.DrawShadows(ref shadowDrawSetting);

    ///
    /// More Code..
    ///
}
```
- 级联阴影以nxn的方式，组成一张Atlas。例如4张级联阴影贴图，就以2x2的方式组成Atlas。
我们可以根据casadeCount，来计算出n，表示为casadeAtlasGridSize。
- casadeResolution是级联阴影的分辨率，等于shadowMapResolution/casadeAtlasGridSize
- 计算出每级casade在Atlas上的偏移位置offsetInAtlas

DrawShadows前，我们需要调整`render target viewport`(因为每级Casade都只往Atlas上分配给自己的一块区域绘制)，在`SetupShadowCasade`中使用如下代码:

```
_commandBuffer.SetViewport(new Rect(offsetInAtlas.x,offsetInAtlas.y,resolution,resolution));

```

这样我们就得到了一张Casaded ShadowMap Texture:


<img src=".imgs/shadow/CasadedDepth.jpeg">

可以看出，由1到4，CasadeShadowMap所包含的场景范围越来越大。

### 疑问
使用Unity中`ComputeDirectionalShadowMatricesAndCullingPrimitives`接口所产生的多级Casade投影矩阵，似乎并不是按分段的方式进行区域分配的，而是一级套一级的方式，例如:

2级CasadeShadowMap的范围，实际上包含了1级的所有区域。而4级则包含了整个场景。暂不清楚这么做的原因。


## 2. 传递相关参数给Shader

为了能正确从Casaded ShadowMap Texture中采样，我们需要准备一些数据给Shader。

首先，我们把当前使用的级联阴影级数放在`_ShadowParams.w`中。

然后再看额外新增的两个参数:

```csharp
/// <summary>
/// 类型Matrix4x4[4]，表示每级Casade从世界到贴图空间的转换矩阵
/// </summary>
public static readonly int WorldToMainLightCasadeShadowMapSpaceMatrices = Shader.PropertyToID("_XWorldToMainLightCasadeShadowMapSpaceMatrices");

/// <summary>
/// 类型Vector4[4],表示每级Casade的空间裁剪包围球
/// </summary>
public static readonly int CasadeCullingSpheres = Shader.PropertyToID("_XCasadeCullingSpheres");

```

- _XCasadeCullingSpheres 用来记录每个级别的Casade空间裁剪包围球，利用这个数据，我们可以在Shader的Fragment中利用像素世界坐标来计算每个像素到底应该属于哪一级的Casade。
- _XWorldToMainLightCasadeShadowMapSpaceMatrices 用来记录每个级别的Casade世界坐标到贴图坐标转化矩阵。

CullingSphere可以直接从`shadowSplitData`中获取:

```csharp
_casadeCullingSpheres[i] = shadowSplitData.cullingSphere;
```

CasadeShadowMapSpaceMatrix的计算方式:

```csharp

///casadeOffsetAndScale是归一化后的，casade在atlas上的offset和scale参数
static Matrix4x4 GetWorldToCasadeShadowMapSpaceMatrix(Matrix4x4 proj, Matrix4x4 view,Vector4 casadeOffsetAndScale)
{
    //检查平台是否zBuffer反转,一般情况下，z轴方向是朝屏幕内，即近小远大。但是在zBuffer反转的情况下，z轴是朝屏幕外，即近大远小。
    if (SystemInfo.usesReversedZBuffer)
    {
        proj.m20 = -proj.m20;
        proj.m21 = -proj.m21;
        proj.m22 = -proj.m22;
        proj.m23 = -proj.m23;
    }
    
    Matrix4x4 worldToShadow = proj * view;
    
    // xyz = xyz * 0.5 + 0.5. 
    // 即将xy从(-1,1)映射到(0,1),z从(-1,1)或(1,-1)映射到(0,1)或(1,0)
    var textureScaleAndBias = Matrix4x4.identity;
    //x = x * 0.5 + 0.5
    textureScaleAndBias.m00 = 0.5f;
    textureScaleAndBias.m03 = 0.5f;

    //y = y * 0.5 + 0.5
    textureScaleAndBias.m11 = 0.5f;
    textureScaleAndBias.m13 = 0.5f;

    //z = z * 0.5 = 0.5
    textureScaleAndBias.m22 = 0.5f;
    textureScaleAndBias.m23 = 0.5f;

    //再将uv映射到casadeShadowMap的空间
    var casadeOffsetAndScaleMatrix = Matrix4x4.identity;

    //x = x * casadeOffsetAndScale.z + casadeOffsetAndScale.x
    casadeOffsetAndScaleMatrix.m00 = casadeOffsetAndScale.z;
    casadeOffsetAndScaleMatrix.m03 = casadeOffsetAndScale.x;

    //y = y * casadeOffsetAndScale.w + casadeOffsetAndScale.y
    casadeOffsetAndScaleMatrix.m11 = casadeOffsetAndScale.w;
    casadeOffsetAndScaleMatrix.m13 = casadeOffsetAndScale.y;

    return casadeOffsetAndScaleMatrix * textureScaleAndBias * worldToShadow;
}
```

## 3. Shader计算

Shader中，我们只需要改造一下之前的`WorldToShadowMapPos`函数即可:


```hlsl

#define ACTIVED_CASADE_COUNT _ShadowParams.w

///将世界坐标转换到ShadowMapTexture空间,返回值的xy为uv，z为深度
float3 WorldToShadowMapPos(float3 positionWS){
    for(int i = 0; i < ACTIVED_CASADE_COUNT; i ++){
        float4 cullingSphere = _XCasadeCullingSpheres[i];
        float3 center = cullingSphere.xyz;
        float radiusSqr = cullingSphere.w * cullingSphere.w;
        float3 d = (positionWS - center);
        //计算世界坐标是否在包围球内。
        if(dot(d,d) <= radiusSqr){
            //如果是，就利用这一级别的Casade来进行采样
            float4x4 worldToCasadeMatrix = _XWorldToMainLightCasadeShadowMapSpaceMatrices[i];
            float4 shadowMapPos = mul(worldToCasadeMatrix,float4(positionWS,1));
            shadowMapPos /= shadowMapPos.w;
            return shadowMapPos;
        }
    }
    //表示超出ShadowMap. 不显示阴影。
    #if UNITY_REVERSED_Z
    return float3(0,0,1);
    #else
    return float3(0,0,0);
    #endif
}

```

# 效果图

最后上一下对比图，在Camera远裁剪面为1000的情况下，分别:

- 无Shadow Distance限制
- Shadow Distance限制到200
- Shadow Distance限制到200并增加4级Casaded Shadow Mapping


## 无ShadowDistance限制

可以看出，近处和中间方块的阴影的形状都不太对
<img src=".imgs/shadow/camera1000_no_limit.jpeg">


## ShadowDistance限制200

中间方块投影的形状边缘出来了，但近处方块边缘还是比较糙

<img src=".imgs/shadow/camera1000_shadowlimit200.jpeg">

## 4级Casaded Shadow Mapping

近处和中间的投影质量都明显好转
<img src=".imgs/shadow/camera1000_casadedshadow.jpeg">

