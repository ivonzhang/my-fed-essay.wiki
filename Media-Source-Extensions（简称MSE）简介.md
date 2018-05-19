# 设计目的
* 运行JS处理流媒体。
* 这个特性允许JavaScript去动态地为<audio>和<video>创建媒体流。
* 它定义了一个MediaSource对象来给HTMLMediaElement提供媒体数据的源。

# 适用场景
* 播放流媒体（m3u8）
* H5直播

# MSE基本数据流
Download -》 **Response.arrayBuffer**(适用fetch/xhr等异步获取流媒体数据) -》 **SourceBuffer**(添加到MediaSource的buffer中) -》 <vedio/> or <autio/>标签
综上，MSE处理的三个基本要素：
1. MediaSource.SourceBuffer资源，通过请求获取并解析到SourceBuffer中
2. MediaSource 的实例对象
3. Video / Audio 媒体元素

# MSE示例化后的状态（readyState）
* `open` MSE实例已经绑定到了媒体元素上，等待接受数据或者正在接受数据
* `closed` MSE实例未绑定到了媒体元素上
* `ended` MSE实例已绑定到媒体元素上，并且所有数据已经接受完毕




