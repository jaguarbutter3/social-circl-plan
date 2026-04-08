<script setup>
defineProps({
  role: String, // 役割名 例: "制作"
  subtitle: String, // サブタイトル 例: "全体管理・事務局"
  copy: String, // キャッチコピー 例: "サークルの心臓"
  description: String, // 役割の一言説明
  tasks: Array // タスクの配列 例: ["タスク1", "タスク2"]
})
</script>

<template>
  <div class="flex style= gap-0 h-full">
    <!-- 左：役割名・コピー・説明 -->
    <div
      class="flex-1 flex flex-col pr-12 border-r border-gray-200"
    >
      <p
        class="text-sm text-[#6b9ab8]/60 tracking-widest uppercase mb-4"
      >
        {{ subtitle }}
      </p>
      <h1 class="text-5xl font-black leading-tight mb-4">
        {{ role }}
      </h1>
      <p
        class="text-lg text-gray-1000 font-light leading-relaxed border-l-2 border-[#6b9ab8]/70 pl-4"
      >
        {{ copy }}
      </p>
      <p class="text-sm text-gray-500 mt-6 leading-relaxed">
        {{ description }}
      </p>
    </div>

    <!-- 右：タスクリスト -->
    <div class="flex-1 flex flex-col pl-12">
      <p
        class="text-sm text-[#6b9ab8]/60 tracking-widest uppercase mb-6"
      >
        主な担当タスク
      </p>
      <ul class="space-y-5">
        <li
          v-for="(task, i) in tasks"
          :key="i"
          class="flex items-start gap-4"
        >
          <span
            class="text-sm font-black text-[#6b9ab8]/30 w-6 shrink-0 leading-tight"
            >{{ String(i + 1).padStart(2, '0') }}</span
          >
          <span
            class="text-base font-black text-[#6b9ab8] leading-snug"
            >{{ task }}</span
          >
        </li>
      </ul>
    </div>
  </div>
</template>
