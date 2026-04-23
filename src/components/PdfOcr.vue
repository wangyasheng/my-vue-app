<template>
  <div class="pdf-ocr-container">
    <div v-if="loading" class="status-overlay">
      正在深度解析文档... {{ renderProgress }}%
    </div>

    <div id="pdf-wrapper" ref="wrapperRef" class="pdf-wrapper">
      <div id="pdf-container" class="pdf-container">
        <div 
          v-for="pageNum in totalPages" 
          :key="pageNum"
          class="pdf-page-node"
        >
          <canvas :ref="el => canvasRefs[pageNum] = el"></canvas>
          <div class="textLayer" :ref="el => textLayerRefs[pageNum] = el"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch, nextTick } from 'vue';

// 1. 导入 Legacy 核心包（v4.x 必须使用 .mjs）
import * as pdfjsLib from 'pdfjs-dist/legacy/build/pdf.mjs';
import { TextLayer } from 'pdfjs-dist/legacy/build/pdf.mjs';

/**
 * 2. 路径纠错方案
 * 如果本地 import 报错，Vite 会停止编译。
 * 这里采用两种备选方案：
 */

// 方案 A：尝试从本地 node_modules 导入（针对 v4.x 标准路径）
import PDFWorkerUrl from 'pdfjs-dist/legacy/build/pdf.worker.mjs?url';

// 方案 B：如果 A 失效（某些环境下找不到路径），这里是兜底 CDN（请确保版本号与 package.json 一致）
const CDN_WORKER_URL = 'https://cdn.jsdelivr.net/npm/pdfjs-dist@4.1.392/legacy/build/pdf.worker.min.mjs';

// 设置 Worker。如果本地路径解析失败，Vite 通常会在构建期报错，
// 此时你可以手动将下面这行改为 pdfjsLib.GlobalWorkerOptions.workerSrc = CDN_WORKER_URL;
pdfjsLib.GlobalWorkerOptions.workerSrc = PDFWorkerUrl;

const props = defineProps({
  pdfBase64: {
    type: String,
    required: true
  }
});

const wrapperRef = ref(null);
const loading = ref(false);
const renderProgress = ref(0);
const totalPages = ref(0);
const canvasRefs = ref({});
const textLayerRefs = ref({});

const renderPdf = async () => {
  if (!props.pdfBase64) return;
  loading.value = true;
  renderProgress.value = 0;
  
  try {
    // 处理 Base64 数据
    const base64Data = props.pdfBase64.replace(/^data:application\/pdf;base64,/, "");
    const binaryData = atob(base64Data);

    const loadingTask = pdfjsLib.getDocument({
      data: binaryData,
      // 解决中文乱码的关键
      cMapUrl: 'https://cdn.jsdelivr.net/npm/pdfjs-dist@4.1.392/cmaps/',
      cMapPacked: true,
    });

    const pdf = await loadingTask.promise;
    totalPages.value = pdf.numPages;

    await nextTick();
    const containerWidth = wrapperRef.value.clientWidth - 40;

    for (let i = 1; i <= pdf.numPages; i++) {
      const page = await pdf.getPage(i);
      const originalViewport = page.getViewport({ scale: 1.0 });
      const scale = containerWidth / originalViewport.width;
      const viewport = page.getViewport({ scale: scale * 1.5 }); // 保持清晰度

      // --- A. 渲染画布 ---
      const canvas = canvasRefs.value[i];
      if (canvas) {
        const context = canvas.getContext('2d');
        canvas.width = viewport.width;
        canvas.height = viewport.height;
        await page.render({ canvasContext: context, viewport }).promise;
      }

      // --- B. 渲染文本层 (v4.x 实例化写法) ---
      const textLayerDiv = textLayerRefs.value[i];
      if (textLayerDiv) {
        textLayerDiv.innerHTML = '';
        textLayerDiv.style.width = `${viewport.width}px`;
        textLayerDiv.style.height = `${viewport.height}px`;

        const textContent = await page.getTextContent();
        
        // v4.x 废弃了 pdfjsLib.renderTextLayer，必须 new TextLayer
        const textInstance = new TextLayer({
          textContentSource: textContent,
          container: textLayerDiv,
          viewport: viewport,
        });
        
        await textInstance.render();
      }

      renderProgress.value = Math.floor((i / pdf.numPages) * 100);
    }
  } catch (error) {
    console.error('PDF 渲染核心崩溃:', error);
  } finally {
    loading.value = false;
  }
};

watch(() => props.pdfBase64, renderPdf);

onMounted(() => {
  renderPdf();
  window.addEventListener('resize', renderPdf);
});

onUnmounted(() => {
  window.removeEventListener('resize', renderPdf);
});
</script>

<style scoped>
.pdf-ocr-container {
  width: 100%;
  height: 100%; /* 撑满父级 pdf-section */
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.pdf-wrapper {
  flex: 1;
  overflow-y: auto; /* 只有这里允许出现滚动条 */
  background-color: #525659;
  padding: 20px 0;
  /* 优化滚动条样式，使其不占用空间 */
  scrollbar-gutter: stable; 
}

.pdf-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 100%;
}
</style>