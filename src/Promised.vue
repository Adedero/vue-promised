<script setup lang="ts" generic="T">
import { ref, watch, onBeforeUnmount } from "vue";

type PromiseFactory<T> = () => Promise<T>;

interface Props<T> {
  promise: Promise<T> | PromiseFactory<T>;
  loadingDelay?: number;
  timeout?: number;
  keepPreviousData?: boolean;
  immediate?: boolean;
}

const props = withDefaults(defineProps<Props<T>>(), {
  loadingDelay: 0,
  timeout: 0,
  keepPreviousData: false,
  immediate: true,
});

const loading = ref(false);
const data = ref<T | null>(null);
const error = ref<{
  originalError: unknown;
  error: Error;
} | null>(null);

let runId = 0;
let timeoutHandle: ReturnType<typeof setTimeout> | null = null;
let loadingDelayHandle: ReturnType<typeof setTimeout> | null = null;

function normalizeError(err: unknown): Error {
  if (err instanceof Error) return err;
  if (typeof err === "string") return new Error(err);
  return new Error(String(err));
}

function resolvePromise(): Promise<T> {
  if (typeof props.promise === "function") {
    return (props.promise as PromiseFactory<T>)();
  }

  return props.promise;
}

async function run() {
  const id = ++runId;

  error.value = null;

  if (!props.keepPreviousData) {
    data.value = null;
  }

  clearTimers();

  if (props.loadingDelay > 0) {
    loadingDelayHandle = setTimeout(() => {
      if (id === runId) loading.value = true;
    }, props.loadingDelay);
  } else {
    loading.value = true;
  }

  if (props.timeout > 0) {
    timeoutHandle = setTimeout(() => {
      if (id !== runId) return;

      error.value = {
        originalError: "Timeout exceeded",
        error: new Error("Timeout exceeded"),
      };

      loading.value = false;
    }, props.timeout);
  }

  try {
    const result = await resolvePromise();

    if (id !== runId) return;

    data.value = result;
  } catch (err) {
    if (id !== runId) return;

    error.value = {
      originalError: err,
      error: normalizeError(err),
    };
  } finally {
    if (id === runId) {
      loading.value = false;
      clearTimers();
    }
  }
}

function retry() {
  run();
}

function clearTimers() {
  if (timeoutHandle) {
    clearTimeout(timeoutHandle);
    timeoutHandle = null;
  }

  if (loadingDelayHandle) {
    clearTimeout(loadingDelayHandle);
    loadingDelayHandle = null;
  }
}

watch(
  () => props.promise,
  () => {
    if (props.immediate) {
      run();
    }
  },
  { immediate: props.immediate },
);

onBeforeUnmount(clearTimers);
</script>

<template>
  <slot :data="data" :loading="loading" :error="error" :retry="retry">
    <!-- loading -->
    <slot v-if="loading" name="loading" :loading="loading" :retry="retry">
      Loading...
    </slot>

    <!-- error -->
    <slot v-else-if="error" name="error" :error="error" :retry="retry">
      {{ error.error.message }}
    </slot>

    <!-- success -->
    <slot v-else-if="data" name="data" :data="data" :retry="retry">
      {{ data }}
    </slot>
  </slot>
</template>
