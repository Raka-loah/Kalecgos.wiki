## 一个极其简单的WOW自动回复插件

当有人私聊你 `love you` 的时候，自动回复 `fuck off`。

```lua
local f = CreateFrame('Frame', nil, UIParent) --事件载体

local function eventHandler(self, event, ...)
    local message, sender = ... --获取事件内容
    if message == 'love you' then --逻辑判断
        SendChatMessage('fuck off', 'WHISPER', nil, sender) --回复
    end
end

f:RegisterEvent('CHAT_MSG_WHISPER') --注册事件
f:SetScript('OnEvent', eventHandler) --把函数绑定到事件
```

## 换做Kalecgos的写法

当有人私聊你 `love you` 的时候，自动回复 `fuck off`。

```python
from Kalecgos.api import * # 不再需要事件载体，因为.py文件本身就是载体

def eventHandler(Event: Event):
    message = Event.message # 获取事件内容
    sender = Event.sender_id
    if message == 'love you': # 逻辑判断
        SendChatMessage('fuck off', 'private', sender) # 回复

RegisterEvent(eventHandler, 'CHAT_MSG_PRIVATE') # 注册事件&绑定到事件，因为不是游戏，没有OnUpdate之类的其他情况，不需要再SetScript多此一举
```

此时我已经知道你对我想说什么了。

fuck off。