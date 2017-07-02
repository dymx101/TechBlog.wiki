### 解决方案：

1. 点击：Edit菜单 -> Project Settings -> Editor.    
2. 在Asset Serialization中选: Force Text.   
3. 对照下面的配置，检查UnityAdsSettings设置.   

`UnityAdsSettings:`    
`m_Enabled: 1`    
`m_InitializeOnStartup: 1`    
`m_TestMode: 0`    
`m_EnabledPlatforms: 4294967295`    
`m_IosGameId: 1458310 (注: 这个ID可以不一样)`    
`m_AndroidGameId: 1458309 (注: 这个ID可以不一样)`    