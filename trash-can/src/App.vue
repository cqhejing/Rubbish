<template>
  <div class="app-container">
    <!-- 设置名字界面 -->
    <div v-if="!userName" class="setup-screen">
      <h1>垃圾桶 🗑️</h1>
      <p class="subtitle">你的情绪垃圾桶，知心好友</p>
      <div class="input-group">
        <input 
          type="text" 
          v-model="inputName" 
          placeholder="请输入你的名字"
          @keyup.enter="setName"
        />
        <button @click="setName">开始对话</button>
      </div>
    </div>

    <!-- 聊天界面 -->
    <div v-else class="chat-screen">
      <!-- 头部 -->
      <div class="chat-header">
        <div class="header-info">
          <span class="chat-title">垃圾桶 🗑️</span>
          <span class="user-name">{{ userName }}</span>
        </div>
        <button class="edit-name-btn" @click="editName">改名</button>
      </div>

      <!-- 消息列表 -->
      <div class="message-list" ref="messageListRef">
        <div 
          v-for="(msg, index) in messages" 
          :key="index" 
          :class="['message', msg.type]"
        >
          <div class="avatar" v-if="msg.type === 'received'">🗑️</div>
          <div class="message-content">
            <div class="message-bubble">{{ msg.text }}</div>
            <div class="message-time">{{ msg.time }}</div>
          </div>
          <div class="avatar" v-if="msg.type === 'sent'">😊</div>
        </div>
      </div>

      <!-- 输入框 -->
      <div class="input-area">
        <input 
          type="text" 
          v-model="inputMessage" 
          placeholder="说点什么吧..."
          @keyup.enter="sendMessage"
        />
        <button @click="sendMessage" :disabled="!inputMessage.trim()">发送</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      userName: '',
      inputName: '',
      inputMessage: '',
      messages: [
        {
          type: 'received',
          text: '嗨，我是你的垃圾桶。有什么想说的，都可以倒给我。',
          time: this.getCurrentTime()
        }
      ]
    }
  },
  mounted() {
    // 从 localStorage 加载用户名字
    const savedName = localStorage.getItem('trashCanUserName')
    if (savedName) {
      this.userName = savedName
    }
    // 从 localStorage 加载聊天记录
    const savedMessages = localStorage.getItem('trashCanMessages')
    if (savedMessages) {
      this.messages = JSON.parse(savedMessages)
    }
  },
  methods: {
    setName() {
      if (this.inputName.trim()) {
        this.userName = this.inputName.trim()
        localStorage.setItem('trashCanUserName', this.userName)
        this.inputName = ''
      }
    },
    editName() {
      const newName = prompt('请输入新名字:', this.userName)
      if (newName && newName.trim()) {
        this.userName = newName.trim()
        localStorage.setItem('trashCanUserName', this.userName)
      }
    },
    sendMessage() {
      if (!this.inputMessage.trim()) return

      const userMsg = {
        type: 'sent',
        text: this.inputMessage.trim(),
        time: this.getCurrentTime()
      }

      this.messages.push(userMsg)
      this.saveMessages()
      this.scrollToBottom()

      const userInput = this.inputMessage.trim()
      this.inputMessage = ''

      // 模拟回复
      setTimeout(() => {
        const reply = this.generateReply(userInput)
        this.messages.push({
          type: 'received',
          text: reply,
          time: this.getCurrentTime()
        })
        this.saveMessages()
        this.scrollToBottom()
      }, 500 + Math.random() * 1000)
    },
    generateReply(input) {
      // 简单的回复逻辑 - 像一个真实的人在倾听和回应
      const responses = [
        '嗯，我在听。',
        '明白了。',
        '然后呢？',
        '我懂你的感受。',
        '说出来会好受些。',
        '没事，有我在。',
        '这确实挺让人难受的。',
        '我能理解。',
        '你做得已经很好了。',
        '慢慢来，不着急。',
        '有时候就是这样。',
        '嗯...',
        '我在。',
        '继续说，我听着。',
        '这不容易。',
        '你已经很勇敢了。',
        '别太苛责自己。',
        '休息一下也没关系。',
        '我明白你的意思。',
        '嗯，说吧。'
      ]

      // 根据输入内容选择更合适的回复
      const lowerInput = input.toLowerCase()
      
      if (lowerInput.includes('难过') || lowerInput.includes('伤心') || lowerInput.includes('痛苦')) {
        return '这种感觉确实不好受。我在这里陪着你。'
      }
      if (lowerInput.includes('生气') || lowerInput.includes('愤怒')) {
        '有情绪是正常的，不用压抑自己。'
      }
      if (lowerInput.includes('累') || lowerInput.includes('疲惫')) {
        return '那就好好休息一下吧，你辛苦了。'
      }
      if (lowerInput.includes('害怕') || lowerInput.includes('担心')) {
        return '害怕是很正常的反应。慢慢来，一切都会好的。'
      }
      if (lowerInput.includes('开心') || lowerInput.includes('高兴')) {
        return '那挺好的。'
      }
      if (lowerInput.includes('?') || lowerInput.includes('？')) {
        return '这个问题，你自己心里其实已经有答案了吧。'
      }
      if (input.length < 5) {
        return '嗯，我在听。'
      }
      if (input.length > 50) {
        return '说了这么多，辛苦你了。我都在听着。'
      }

      // 随机选择一个回复
      return responses[Math.floor(Math.random() * responses.length)]
    },
    getCurrentTime() {
      const now = new Date()
      const hours = String(now.getHours()).padStart(2, '0')
      const minutes = String(now.getMinutes()).padStart(2, '0')
      return `${hours}:${minutes}`
    },
    scrollToBottom() {
      this.$nextTick(() => {
        if (this.$refs.messageListRef) {
          this.$refs.messageListRef.scrollTop = this.$refs.messageListRef.scrollHeight
        }
      })
    },
    saveMessages() {
      localStorage.setItem('trashCanMessages', JSON.stringify(this.messages))
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background-color: #f5f5f5;
}

.app-container {
  max-width: 600px;
  margin: 0 auto;
  height: 100vh;
  background-color: #f5f5f5;
}

/* 设置名字界面 */
.setup-screen {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100vh;
  padding: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.setup-screen h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
}

.subtitle {
  font-size: 1.1rem;
  margin-bottom: 40px;
  opacity: 0.9;
}

.input-group {
  width: 100%;
  max-width: 350px;
}

.input-group input {
  width: 100%;
  padding: 15px 20px;
  border: none;
  border-radius: 25px;
  font-size: 16px;
  margin-bottom: 15px;
  outline: none;
}

.input-group button {
  width: 100%;
  padding: 15px;
  border: none;
  border-radius: 25px;
  background-color: #4CAF50;
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.input-group button:hover {
  background-color: #45a049;
}

/* 聊天界面 */
.chat-screen {
  display: flex;
  flex-direction: column;
  height: 100vh;
}

.chat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  background-color: #ededed;
  border-bottom: 1px solid #dcdcdc;
}

.header-info {
  display: flex;
  flex-direction: column;
}

.chat-title {
  font-size: 18px;
  font-weight: 600;
  color: #333;
}

.user-name {
  font-size: 12px;
  color: #999;
  margin-top: 2px;
}

.edit-name-btn {
  padding: 6px 12px;
  border: 1px solid #07c160;
  background-color: transparent;
  color: #07c160;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
}

.edit-name-btn:hover {
  background-color: #07c160;
  color: white;
}

.message-list {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
  background-color: #f5f5f5;
}

.message {
  display: flex;
  margin-bottom: 20px;
  align-items: flex-end;
}

.message.sent {
  flex-direction: row-reverse;
}

.avatar {
  font-size: 36px;
  margin: 0 10px;
}

.message-content {
  max-width: 70%;
}

.message-bubble {
  padding: 12px 16px;
  border-radius: 8px;
  font-size: 15px;
  line-height: 1.5;
  word-wrap: break-word;
}

.message.received .message-bubble {
  background-color: white;
  color: #333;
  border-top-left-radius: 4px;
}

.message.sent .message-bubble {
  background-color: #95ec69;
  color: #333;
  border-top-right-radius: 4px;
}

.message-time {
  font-size: 11px;
  color: #999;
  margin-top: 5px;
  text-align: center;
}

.input-area {
  display: flex;
  padding: 10px 15px;
  background-color: #f7f7f7;
  border-top: 1px solid #e0e0e0;
  gap: 10px;
}

.input-area input {
  flex: 1;
  padding: 12px 15px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 15px;
  outline: none;
  transition: border-color 0.3s;
}

.input-area input:focus {
  border-color: #07c160;
}

.input-area button {
  padding: 12px 20px;
  background-color: #07c160;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 15px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.input-area button:hover:not(:disabled) {
  background-color: #06ad5b;
}

.input-area button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

/* 滚动条样式 */
.message-list::-webkit-scrollbar {
  width: 6px;
}

.message-list::-webkit-scrollbar-track {
  background: #f1f1f1;
}

.message-list::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 3px;
}

.message-list::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8;
}
</style>
