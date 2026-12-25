<script setup>
import { computed, nextTick, onBeforeUnmount, provide, ref, watch } from 'vue'

defineOptions({
  inheritAttrs: false
})

const props = defineProps({
  modelValue: {
    type: Boolean,
    default: false
  },
  title: {
    type: String,
    default: ''
  },
  description: {
    type: String,
    default: ''
  },
  side: {
    type: String,
    default: 'right',
    validator: (value) => ['right', 'left', 'bottom', 'top'].includes(value)
  },
  mobileBottom: {
    type: Boolean,
    default: true
  },
  size: {
    type: String,
    default: 'lg',
    validator: (value) => ['sm', 'md', 'lg', 'xl', 'full'].includes(value)
  },
  closeOnBackdrop: {
    type: Boolean,
    default: true
  },
  closeOnEscape: {
    type: Boolean,
    default: true
  },
  showCloseButton: {
    type: Boolean,
    default: true
  },
  closeLabel: {
    type: String,
    default: ''
  },
  autoFocus: {
    type: Boolean,
    default: false
  },
  panelClass: {
    type: String,
    default: ''
  },
  bodyClass: {
    type: String,
    default: 'flex-1 overflow-y-auto px-6 py-5'
  },
  headerClass: {
    type: String,
    default: 'flex items-start justify-between gap-4 border-b border-slate-200 px-6 py-5 shrink-0'
  },
  footerClass: {
    type: String,
    default: 'border-t border-slate-200 bg-white px-6 py-4 shrink-0'
  },
  zIndexClass: {
    type: String,
    default: 'z-50'
  }
})

const emit = defineEmits(['update:modelValue', 'open', 'close'])

const panelRef = ref(null)
const isClosing = ref(false)
provide('baseSheetClosing', isClosing)
const titleId = `base-sheet-title-${Math.random().toString(36).slice(2, 9)}`
const descriptionId = `base-sheet-desc-${Math.random().toString(36).slice(2, 9)}`

let previousBodyOverflow = ''
let isBodyLocked = false

const isHorizontalSide = computed(() => props.side === 'right' || props.side === 'left')
const useMobileBottom = computed(() => props.mobileBottom && isHorizontalSide.value)

const sizeClass = computed(() => {
  if (props.side === 'top' || props.side === 'bottom') {
    const verticalMap = {
      sm: 'max-h-[45vh]',
      md: 'max-h-[65vh]',
      lg: 'max-h-[85vh]',
      xl: 'max-h-[92vh]',
      full: 'h-[100dvh] max-h-[100dvh]'
    }
    return verticalMap[props.size] || verticalMap.lg
  }

  const horizontalMap = {
    sm: 'sm:max-w-sm',
    md: 'sm:max-w-md',
    lg: 'sm:max-w-xl',
    xl: 'sm:max-w-2xl',
    full: 'sm:max-w-full'
  }

  const mobileHeight = useMobileBottom.value ? 'max-h-[92vh] sm:max-h-none' : ''
  return `${horizontalMap[props.size] || horizontalMap.lg} ${mobileHeight}`.trim()
})

const containerPositionClass = computed(() => {
  if (useMobileBottom.value) {
    return props.side === 'right'
      ? 'items-end justify-center sm:items-stretch sm:justify-end'
      : 'items-end justify-center sm:items-stretch sm:justify-start'
  }

  const positionMap = {
    right: 'items-stretch justify-end',
    left: 'items-stretch justify-start',
    bottom: 'items-end justify-center',
    top: 'items-start justify-center'
  }
  return positionMap[props.side] || positionMap.right
})

const panelShapeClass = computed(() => {
  if (useMobileBottom.value) {
    return props.side === 'right'
      ? 'w-full rounded-t-3xl sm:h-full sm:rounded-none sm:rounded-l-3xl'
      : 'w-full rounded-t-3xl sm:h-full sm:rounded-none sm:rounded-r-3xl'
  }

  const shapeMap = {
    right: 'h-full w-full sm:rounded-l-3xl',
    left: 'h-full w-full sm:rounded-r-3xl',
    bottom: 'w-full rounded-t-3xl',
    top: 'w-full rounded-b-3xl'
  }
  return shapeMap[props.side] || shapeMap.right
})

const getSheetSideClass = computed(() => {
  if (useMobileBottom.value) {
    return props.side === 'right' ? 'base-sheet--right-responsive' : 'base-sheet--left-responsive'
  }
  return `base-sheet--${props.side}`
})

const showHandle = computed(() => props.side === 'bottom' || useMobileBottom.value)

const close = () => {
  if (!props.modelValue) return
  isClosing.value = true
  emit('update:modelValue', false)
  emit('close')
}

const onBackdropClick = () => {
  if (!props.closeOnBackdrop) return
  close()
}

const handleKeydown = (event) => {
  if (event.key !== 'Escape') return
  if (!props.modelValue || !props.closeOnEscape) return
  close()
}

const lockBodyScroll = () => {
  if (typeof document === 'undefined' || isBodyLocked) return
  previousBodyOverflow = document.body.style.overflow
  document.body.style.overflow = 'hidden'
  isBodyLocked = true
}

const unlockBodyScroll = () => {
  if (typeof document === 'undefined' || !isBodyLocked) return
  document.body.style.overflow = previousBodyOverflow
  isBodyLocked = false
}

const focusFirstField = async () => {
  if (!props.autoFocus) return
  await nextTick()
  const el = panelRef.value?.querySelector(
    'input:not([disabled]):not([type="hidden"]), select:not([disabled]), textarea:not([disabled]), [tabindex]:not([tabindex="-1"])'
  )
  el?.focus({ preventScroll: true })
}

watch(
  () => props.modelValue,
  (isOpen) => {
    if (isOpen) {
      isClosing.value = false
      lockBodyScroll()
      if (typeof window !== 'undefined') {
        window.addEventListener('keydown', handleKeydown)
      }
      emit('open')
      focusFirstField()
    } else {
      isClosing.value = true
      unlockBodyScroll()
      if (typeof window !== 'undefined') {
        window.removeEventListener('keydown', handleKeydown)
      }
    }
  },
  { immediate: true }
)

onBeforeUnmount(() => {
  unlockBodyScroll()
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeydown)
  }
})

defineExpose({ close })
</script>

<template>
  <Teleport to="body">
    <Transition name="base-sheet" :duration="280">
      <div
        v-if="modelValue"
        :class="['fixed inset-0 flex', zIndexClass, containerPositionClass, getSheetSideClass]"
      >
        <!-- Backdrop -->
        <div
          data-sheet-close
          class="base-sheet__backdrop fixed inset-0 bg-slate-900/40 backdrop-blur-[2px]"
          aria-hidden="true"
          @mousedown.prevent
          @click="onBackdropClick"
        />

        <!-- Sheet Panel -->
        <div
          ref="panelRef"
          v-bind="$attrs"
          role="dialog"
          aria-modal="true"
          :aria-labelledby="title || $slots.header ? titleId : undefined"
          :aria-describedby="description ? descriptionId : undefined"
          :class="[
            'base-sheet__panel relative z-10 flex flex-col bg-white shadow-2xl outline-none',
            panelShapeClass,
            sizeClass,
            panelClass
          ]"
        >
          <!-- Drag / mobile indicator handle -->
          <div
            v-if="showHandle"
            :class="[
              'flex justify-center pt-3 pb-1 shrink-0',
              useMobileBottom ? 'sm:hidden' : ''
            ]"
          >
            <span class="h-1.5 w-12 rounded-full bg-slate-200" aria-hidden="true" />
          </div>

          <!-- Header -->
          <div v-if="$slots.header || title || description || showCloseButton" :class="headerClass">
            <slot name="header" :close="close">
              <div class="min-w-0">
                <h2
                  v-if="title"
                  :id="titleId"
                  class="text-lg font-semibold text-slate-900"
                >
                  {{ title }}
                </h2>
                <p
                  v-if="description"
                  :id="descriptionId"
                  class="mt-0.5 text-sm text-slate-500"
                >
                  {{ description }}
                </p>
              </div>

              <button
                v-if="showCloseButton"
                type="button"
                data-sheet-close
                :aria-label="closeLabel || 'Tutup'"
                class="shrink-0 rounded-lg p-1.5 text-sm font-medium text-slate-500 transition hover:bg-slate-100 hover:text-slate-900 focus:outline-none focus:ring-2 focus:ring-blue-500/30"
                @mousedown.prevent
                @click="close"
              >
                <span v-if="closeLabel" class="px-1">{{ closeLabel }}</span>
                <svg
                  v-else
                  class="h-5 w-5"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M6 18L18 6M6 6l12 12"
                  />
                </svg>
              </button>
            </slot>
          </div>

          <!-- Body -->
          <div :class="bodyClass">
            <slot :close="close" />
          </div>

          <!-- Optional Footer -->
          <div v-if="$slots.footer" :class="footerClass">
            <slot name="footer" :close="close" />
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<style scoped>
.base-sheet-enter-active .base-sheet__backdrop,
.base-sheet-leave-active .base-sheet__backdrop {
  transition: opacity 0.25s ease;
}

.base-sheet-enter-from .base-sheet__backdrop,
.base-sheet-leave-to .base-sheet__backdrop {
  opacity: 0;
}

.base-sheet-enter-active .base-sheet__panel,
.base-sheet-leave-active .base-sheet__panel {
  transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
}

.base-sheet--right.base-sheet-enter-from .base-sheet__panel,
.base-sheet--right.base-sheet-leave-to .base-sheet__panel {
  transform: translateX(100%);
}

.base-sheet--left.base-sheet-enter-from .base-sheet__panel,
.base-sheet--left.base-sheet-leave-to .base-sheet__panel {
  transform: translateX(-100%);
}

.base-sheet--bottom.base-sheet-enter-from .base-sheet__panel,
.base-sheet--bottom.base-sheet-leave-to .base-sheet__panel {
  transform: translateY(100%);
}

.base-sheet--top.base-sheet-enter-from .base-sheet__panel,
.base-sheet--top.base-sheet-leave-to .base-sheet__panel {
  transform: translateY(-100%);
}

.base-sheet--right-responsive.base-sheet-enter-from .base-sheet__panel,
.base-sheet--right-responsive.base-sheet-leave-to .base-sheet__panel,
.base-sheet--left-responsive.base-sheet-enter-from .base-sheet__panel,
.base-sheet--left-responsive.base-sheet-leave-to .base-sheet__panel {
  transform: translateY(100%);
}

@media (min-width: 640px) {
  .base-sheet--right-responsive.base-sheet-enter-from .base-sheet__panel,
  .base-sheet--right-responsive.base-sheet-leave-to .base-sheet__panel {
    transform: translateX(100%);
  }

  .base-sheet--left-responsive.base-sheet-enter-from .base-sheet__panel,
  .base-sheet--left-responsive.base-sheet-leave-to .base-sheet__panel {
    transform: translateX(-100%);
  }
}
</style>
