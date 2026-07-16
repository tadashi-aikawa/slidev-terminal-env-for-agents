<script setup lang="ts">
type CalloutType = "info" | "tip" | "warning" | "danger" | "note";

const props = withDefaults(
  defineProps<{
    type?: CalloutType;
    title?: string;
    icon?: string;
  }>(),
  { type: "info" },
);

// アイコンはMaterial Design Icons(24x24)のパスデータ
const presets: Record<
  CalloutType,
  { iconPath: string; title: string; color: string }
> = {
  info: {
    iconPath:
      "M11,9H13V7H11M12,20C7.59,20 4,16.41 4,12C4,7.59 7.59,4 12,4C16.41,4 20,7.59 20,12C20,16.41 16.41,20 12,20M12,2A10,10 0 0,0 2,12A10,10 0 0,0 12,22A10,10 0 0,0 22,12A10,10 0 0,0 12,2M11,17H13V11H11V17Z",
    title: "INFO",
    color: "#3b82f6",
  },
  tip: {
    iconPath:
      "M12,2A7,7 0 0,0 5,9C5,11.38 6.19,13.47 8,14.74V17A1,1 0 0,0 9,18H15A1,1 0 0,0 16,17V14.74C17.81,13.47 19,11.38 19,9A7,7 0 0,0 12,2M9,21A1,1 0 0,0 10,22H14A1,1 0 0,0 15,21V20H9V21M12,4A5,5 0 0,1 17,9C17,11.05 15.77,12.81 14,13.58V16H10V13.58C8.23,12.81 7,11.05 7,9A5,5 0 0,1 12,4Z",
    title: "TIP",
    color: "#3db680",
  },
  warning: {
    iconPath: "M12,2L1,21H23M12,6L19.53,19H4.47M11,10V14H13V10M11,16V18H13V16",
    title: "WARNING",
    color: "#e6a23c",
  },
  danger: {
    iconPath:
      "M8.27,3L3,8.27V15.73L8.27,21H15.73L21,15.73V8.27L15.73,3M8.41,7L12,10.59L15.59,7L17,8.41L13.41,12L17,15.59L15.59,17L12,13.41L8.41,17L7,15.59L10.59,12L7,8.41",
    title: "DANGER",
    color: "#e05661",
  },
  note: {
    iconPath:
      "M14.06,9L15,9.94L5.92,19H5V18.08L14.06,9M17.66,3C17.41,3 17.15,3.1 16.96,3.29L15.13,5.12L18.88,8.87L20.71,7.04C21.1,6.65 21.1,6 20.71,5.63L18.37,3.29C18.17,3.09 17.92,3 17.66,3M14.06,6.19L3,17.25V21H6.75L17.81,9.94L14.06,6.19Z",
    title: "NOTE",
    color: "#9aa0ab",
  },
};

const preset = presets[props.type];
</script>

<template>
  <div class="callout" :style="{ '--callout-color': preset.color }">
    <div class="callout-title">
      <span v-if="icon" class="callout-icon">{{ icon }}</span>
      <svg v-else class="callout-icon" viewBox="0 0 24 24">
        <path :d="preset.iconPath" fill="currentColor" />
      </svg>
      <span>{{ title ?? preset.title }}</span>
    </div>
    <div class="callout-body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
/* デフォルトmarginは:whereで詳細度を0にし、mt-16等のユーティリティで上書き可能にする */
:where(.callout) {
  margin: 0.8em 0;
}

.callout {
  padding: 0.5em 0.8em 0.55em;
  border-radius: 12px;
  border: 1px solid color-mix(in srgb, var(--callout-color) 35%, transparent);
  border-left: 6px solid var(--callout-color);
  background: color-mix(
    in srgb,
    var(--callout-color) 7%,
    var(--color-background)
  );
}

.callout-title {
  display: flex;
  align-items: center;
  gap: 0.4em;
  font-size: 0.75em;
  font-weight: bold;
  letter-spacing: 0.08em;
  color: var(--callout-color);
}

.callout-icon {
  width: 1.25em;
  height: 1.25em;
  flex-shrink: 0;
  line-height: 1;
}

.callout-body {
  margin-top: 0.15em;
  font-size: 0.7em;
  line-height: 1.5;
  color: var(--color-foreground);
}

.callout-body :deep(p) {
  margin: 0;
  font-size: inherit;
}

.callout-body :deep(ul),
.callout-body :deep(ol) {
  margin: 0;
}
</style>
