# Addressable


### addressable地址，Prefab，GO的区别

1. Addressables.LoadAssetAsync读取的结果是一个 AsyncOperationHandle<T>，异步操作句柄，可以存储该句柄，在进行异步/同步的加载prefab
 AsyncOperationHandle<T> handle = Addressables.LoadAssetAsync<T>(address);的时间开销是通过地址找到prefab，速度会比较慢吗？有时间成本，handle表示加载凭据，可以查询加载状态，加载资源信息，加载的result（就是该prefab）
2. 拿到prefab后，在初始化，也会有创建、回收内存的开销
 
