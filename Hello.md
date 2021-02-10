
# Hello Cube

作为开篇，先定一个小目标，绘制一个Cube。

# 创建自定义渲染管线

非常简单，只需要以下的代码:

```csharp

[CreateAssetMenu(menuName = "SRPLearn/XRendererPipelineAsset")]
public class XRendererPipelineAsset : RenderPipelineAsset
{
    protected override RenderPipeline CreatePipeline()
    {
        return new XRenderPipeline();
    }
}


public class XRenderPipeline : RenderPipeline
{
    protected override void Render(ScriptableRenderContext context, Camera[] cameras)
    {
    }
}

```

然后右键->Create->SRPLearn->XRendererPipelineAsset，创建一个XRendererPipelineAsset资源文件，配置到`Edit/ProjectSetting/Graphic`中即可。

目前这条渲染管线什么都没做，所以场景中是一片漆黑，即使创建了Cube，也是看不到的。

# 绘制对象

首先，我们看到Render函数有两个参数，分别是`ScriptableRenderContext`与`Camera[]`数组。Camera数组包含了GameView中玩家创建的所有摄像机，以及SceneView中的编辑器摄像机。
我们需要对每个摄像机，做单独的渲染操作。

```csharp
protected override void Render(ScriptableRenderContext context, Camera[] cameras)
{
    //遍历摄像机，进行渲染
    foreach(var camera in cameras){
        RenderPerCamera(context,camera);
    }
    //提交渲染命令
    context.Submit();
}
```

RenderPerCamera实现:

```csharp

private void RenderPerCamera(ScriptableRenderContext context,Camera camera){
    //设置摄像机参数
    context.SetupCameraProperties(camera);
    //对场景进行裁剪
    camera.TryGetCullingParameters( out var cullingParams);
    var cullingResults = context.Cull(ref cullingParams);
    var sortingSetting = new SortingSettings(camera);
    var drawSetting = new DrawingSettings(_shaderTag,sortingSetting);
    var filterSetting = new FilteringSettings(RenderQueueRange.all);
    //绘制物体
    context.DrawRenderers(cullingResults,ref drawSetting,ref filterSetting);
}

```

其中`_shaderTag`定义如下:

```csharp

private ShaderTagId _shaderTag = new ShaderTagId("ForwardBase");

```

这表示，我们只会绘制Shader的`LightMode`为`ForwardBase`的物体。(因为目前创建的Cube，默认使用Builtin的Standard材质，其LightMode为ForwardBase)

这样，场景中就能正常显示创建的Cube了。

<img src=".imgs/hello/Hello-Cube.jpeg">

但是你会发现`Directional Light`无论如何调整，都不起效果。 那是因为我们还没在渲染管线中加入灯光控制。