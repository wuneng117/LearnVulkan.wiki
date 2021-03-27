# 初始化————与设备握手的过程
## 枚举实例层属性
12321312啊实打实
    /*** 1.枚举势力的层属性 ***/
`// 获取实例层的数量`
`uint32_t instanceLayerCount;`

`// 设置第二个参数为NULL即可返回层的数量`
`vkEnumerateInstanceLayerProperties(&instanceLayerCount, NULL);`

`vkLayerProperties *layerProperty = NULL;`
`vkEnumerateInstanceLayerProperties(*instanceLayerCount, layerProperty);`

`// 遍历每一个可用的实例层，获取功能扩展信息`
`foreach layerPropery {`
    `VKExtensionProperties *instanceExtensions;`
    `res = vkEnumerateInstanceExtensionProperties(layer_name, &instanceLayerCount, instanceExtensions);`
`}`

## 创建实例

