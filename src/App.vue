<template>
  <div class="app-container">
    <div v-if="!pdfBase64" class="upload-entrance">
      <div class="upload-card">
        <h2>📂 PDF 专家工作站</h2>
        <p>请上传 PDF 文档以开启解析</p>
        <input type="file" accept="application/pdf" @change="handleFileUpload" id="file-input" hidden />
        <label for="file-input" class="upload-btn">选择并上传文档</label>
      </div>
    </div>

    <div v-else class="workspace">
      <header class="toolbar">
        <button class="btn secondary" @click="resetPdf">🔄 更换 PDF</button>
        <button class="btn primary" @click="toggleAi">🤖 AI 助手</button>
      </header>

      <main class="main-content" :class="{ 'with-sidebar': showAi }">
        <div class="pdf-section">
          <PdfOcr :pdfBase64="pdfBase64" />
        </div>

        <aside v-if="showAi" class="ai-sidebar">
          <div class="ai-header">对话助手</div>
          <div class="chat-history"></div>
          <div class="chat-input-wrapper">
            <input type="text" placeholder="输入问题..." />
          </div>
        </aside>
      </main>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import PdfOcr from './components/PdfOcr.vue';

const pdfBase64 = ref("");
const showAi = ref(false);

// 处理文件上传并转为 Base64
const handleFileUpload = (event) => {
  const file = event.target.files[0];
  if (!file) return;

  const reader = new FileReader();
  reader.onload = (e) => {
    // 这里的 e.target.result 是带有 data:application/pdf;base64, 前缀的字符串
    // 我们只需要后面的数据部分传给 pdf.js
    const base64String = e.target.result.split(',')[1];
    pdfBase64.value = base64String;
  };
  reader.readAsDataURL(file);
};

const resetPdf = () => {
  pdfBase64.value = "";
  showAi.value = false;
};

const toggleAi = () => {
  showAi.value = !showAi.value;
};
</script>

<style scoped>
/* 核心：锁定视口高度，禁止外层滚动 */
.app-container {
  width: 100vw;
  height: 100vh;
  margin: 0;
  padding: 0;
  overflow: hidden; /* 关键：禁止全局滚动条 */
  display: flex;
  flex-direction: column;
  background-color: #f5f7f9;
}

/* 上传界面：保持绝对居中 */
.upload-entrance {
  flex: 1; /* 撑满剩余空间 */
  display: flex;
  justify-content: center;
  align-items: center;
}

/* 解析后的工作空间布局 */
.workspace {
  display: flex;
  flex-direction: column;
  height: 100%; /* 继承 app-container 的 100vh */
  position: relative;
}

.main-content {
  display: flex;
  flex: 1; /* 自动填充剩余高度 */
  overflow: hidden; /* 内部内容超出时，由子组件处理滚动 */
}

.pdf-section {
  flex: 1;
  height: 100%;
  position: relative;
  overflow: hidden; /* 让 PdfOcr 组件内部自己滚动 */
}
</style>