<script setup lang="ts">
import { MIGRATION_NOTICE } from '~/data/migrationNotice';

// 公告弹窗只在每个新会话首次访问时弹出一次；关闭后记入 sessionStorage，
// 避免站内跳转或刷新反复打扰。服务端没有 sessionStorage，先按关闭渲染，
// 挂载后再决定是否打开，与 ThemeToggle 同一套 hydration 处理。
const SEEN_KEY = 'pidanui:github-pages-revert-notice-seen';
const open = ref(false);

onMounted(() => {
  try {
    if (window.sessionStorage.getItem(SEEN_KEY) !== '1') open.value = true;
  } catch {
    // 隐私模式禁用存储时本次访问照常弹出
    open.value = true;
  }
});

// 无论点按钮、Esc 还是点遮罩关闭，都记一次已读，避免本次会话内反复弹出。
function onOpenChange(value: boolean) {
  open.value = value;
  if (!value) {
    try {
      window.sessionStorage.setItem(SEEN_KEY, '1');
    } catch {
      // 存储不可用时仅在本次会话不再弹出
    }
  }
}
</script>

<template>
  <UModal :open="open" title="站点部署方式变更公告" :close="false" @update:open="onOpenChange">
    <template #body>
      <div class="space-y-4 text-sm leading-relaxed text-muted">
        <UAlert
          color="primary"
          variant="soft"
          icon="i-lucide-megaphone"
          title="本网站已滚回 GitHub Pages"
          description="为方便项目组及社区其他成员继续维护，部署方式已由 Cloudflare Workers 滚回 GitHub Pages。"
        />
        <p>
          {{ MIGRATION_NOTICE }}
        </p>
      </div>
    </template>

    <template #footer>
      <div class="flex justify-end gap-2">
        <UButton label="我知道了" color="neutral" variant="subtle" @click="onOpenChange(false)" />
      </div>
    </template>
  </UModal>
</template>
