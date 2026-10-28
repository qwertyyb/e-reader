<template>
  <c-dialog @close="$emit('close')"
    :visible="props.visible"
    height="90vh"
    title="全文搜索">
    <section class="search-section">
      <header class="search-header">
        <div class="search-input">
          <span class="material-symbols-outlined search-icon">search</span>
          <input type="text" v-model.trim="keyword" />
          <span class="material-symbols-outlined close-icon pointer" v-if="keyword" @click="clearSearch">close</span>
          <span class="material-symbols-outlined regexp-icon pointer"
            :class="{active: isRegExp}"
            @click="isRegExp = !isRegExp">regular_expression</span>
          <span class="search-btn" @click="search()">搜索</span>
        </div>
        <keyword-candidates v-if="!loading && !completed" :book-id="bookId" @selected="search"></keyword-candidates>
      </header>
      <div class="search-empty-results" v-if="completed && results.length <= 0">
        <span class="material-symbols-outlined icon">find_in_page</span>
        <p class="empty-title">未找到结果</p>
      </div>
      <dynamic-scroller
        v-else
        class="search-result-list"
        data-key="id"
        :items="results"
        :min-item-size="54"
        ref="catalog"
        item-class="virtual-result-item"
      >
        <template v-slot="{ item, index, active }">
          <dynamic-scroller-item
            :item="item"
            :active="active"
            :index="index"
          >
            <div class="search-result-chapter pointer"
              :data-catalog-level="item.chapter.level || 1"
              :data-catalog-id="item.id">
              <h3 class="chapter-title" :class="{ current: item.chapter.id === readingChapter?.id }">
                {{ item.chapter.title }}
                <span v-if="item.chapter.id === readingChapter?.id" class="current-tag">在读</span>
              </h3>
              <ul class="chapter-result-list">
                <li v-for="(result, index) in item.results"
                  :key="index"
                  @click="toResult(item, result)"
                  class="chapter-result-item">
                  <div class="result-text" v-html="result.text"></div>
                </li>
              </ul>
            </div>
          </dynamic-scroller-item>
        </template>
      </dynamic-scroller>
      <span
        v-if="canLocateChapter"
        class="locate-current material-symbols-outlined pointer"
        @click="scrollToCurrentChapter"
      >my_location</span>
    </section>
  </c-dialog>
</template>

<script setup lang="ts">
import { computed, inject, nextTick, ref, useTemplateRef, type ComputedRef } from 'vue';
import { DynamicScroller, DynamicScrollerItem } from 'vue-virtual-scroller'
import CDialog from '@/components/common/CDialog.vue';
import KeywordCandidates from '@/components/KeywordCandidates.vue';
import { localBookService } from '@/services/LocalBookService';
import { contentStore, keywordsStore } from '@/services/storage';
import { showToast } from '@/utils';

const props = defineProps<{
  bookId: string | number,
  visible: boolean
}>()

const emits = defineEmits<{
  close: [],
  jump: [{ cursor: number, chapterId: string }]
}>()

interface IResult {
  id: string;
  chapter: IChapter;
  results: {
    text: string;
    cursor: number;
  }[]
}

const keyword = ref('')
const isRegExp = ref(false)
const loading = ref(false)
const completed = ref(false)
const results = ref<IResult[]>([])
const readingChapter = inject<ComputedRef<IChapter | undefined>>('chapter')
const resultListRef = useTemplateRef('catalog')

const canLocateChapter = computed(() => {
  return completed.value && results.value.length > 0 && !!readingChapter?.value
})

const clearSearch = () => {
  keyword.value = ''
  loading.value = false
  completed.value = false
  isRegExp.value = false
  results.value = []
}

const search = async (candidate?: IKeyword) => {
  if (candidate) {
    keyword.value = candidate.keyword
  }
  if (!keyword.value.trim()) {
    clearSearch()
    return;
  }
  loading.value = true
  completed.value = false
  results.value = []
  const { content } = await contentStore.get(Number(props.bookId))
  const chapterList = await localBookService.getChapterList(String(props.bookId))
  const query = keyword.value.trim()
  if (candidate) {
    Promise.resolve().then(async () => {
      keywordsStore.updateLastUsedAt(candidate.id)
    })
  } else {
    Promise.resolve().then(async () => {
      const date = new Date().toISOString()
      await keywordsStore.add({ keyword: query, bookId: Number(props.bookId), createdAt: date, lastUsedAt: date })
    })
  }
  const reg = isRegExp.value ? new RegExp(query) : null
  const txts = content.split('\n')
  const nextResults: IResult[] = []
  chapterList.forEach((chapter) => {
    const chapterResults: IResult = {
      id: chapter.id,
      chapter,
      results: [],
    }
    const lines = txts.slice(chapter.cursorStart, chapter.cursorEnd)
    lines.forEach((line, index) => {
      const match = isRegExp.value && reg ? reg.test(line.trim()) : line.trim().includes(query)
      if (match) {
        chapterResults.results.push({
          text: line.trim().replaceAll(query, '<mark>$&</mark>'),
          cursor: index + chapter.cursorStart,
        })
      }
    })
    if (chapterResults.results.length > 0) {
      nextResults.push(chapterResults)
    }
  })
  results.value = nextResults
  completed.value = true
  loading.value = false
}

const nearestResultIndex = (current: IChapter) => {
  let nearestIndex = 0
  let nearestDistance = Number.POSITIVE_INFINITY
  results.value.forEach((item, index) => {
    const distance = Math.abs(item.chapter.cursorStart - current.cursorStart)
    if (distance < nearestDistance) {
      nearestDistance = distance
      nearestIndex = index
    }
  })
  return nearestIndex
}

const scrollToCurrentChapter = async () => {
  const current = readingChapter?.value
  if (!current || results.value.length === 0) return
  const exactIndex = results.value.findIndex(item => item.chapter.id === current.id)
  const index = exactIndex >= 0 ? exactIndex : nearestResultIndex(current)
  const chapterId = results.value[index].chapter.id
  resultListRef.value?.scrollToItem(index)
  await nextTick()
  if (exactIndex < 0) {
    showToast('当前章节没有匹配结果，已定位到相近章节')
  }
}

const toResult = (source: IResult, result: { cursor: number, text: string }) => {
  // Handle result click
  emits('jump', {
    cursor: result.cursor,
    chapterId: source.chapter.id,
  })
}

</script>

<style lang="scss" scoped>
.search-section {
  display: flex;
  flex-direction: column;
  height: 100%;
  position: relative;
  & > * {
    width: 100%;
  }
}
.search-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-bottom: 12px;
  & > * {
    width: 100%;
  }
}
.search-section > .locate-current {
  position: absolute;
  right: 4px;
  bottom: 8px;
  z-index: 2;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 22px;
  line-height: 40px;
  border-radius: 50%;
  color: var(--theme-color);
  background: color-mix(in srgb, var(--bg-color) 72%, transparent);
  border: 1px solid color-mix(in srgb, var(--theme-color) 35%, transparent);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.16);
}
.search-header .search-input {
  display: flex;
  align-items: center;
  position: relative;
  flex: 1;
  background: var(--card-light-bg-color-1);
  border-radius: 9999px;
  padding: 4px 8px;
  height: 30px;
}
.search-icon {
  font-size: 20px;
  color: gray;

}
.search-input input {
  outline: none;
  border: none;
  background: none;
  padding: 4px 32px 4px 4px;
  font-size: 14px;
  flex: 1;
}
.search-btn {
  font-size: 14px;
  padding-left: 12px;
  padding-right: 8px;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  cursor: pointer;
  white-space: nowrap;
  &::before {
    position: absolute;
    left: 0;
    top: 50%;
    transform: translateY(-50%);
    content: '';
    display: block;
    width: 1px;
    height: 14px;
    background: var(--card-light-bg-color);
  }
}
.regexp-icon {
  font-size: 18px;
  opacity: 0.6;
  padding: 0 4px;
  height: 30px;
  line-height: 30px;
  margin-right: 8px;
}
.regexp-icon.active {
  background: var(--selected-bg-color);
  color: var(--selected-text-color);
}
.close-icon {
  font-size: 12px;
  font-weight: 600;
  border-radius: 999px;
  background: var(--grey-color-3);
  padding: 2px;
  color: var(--card-bg-color);
  margin-right: 8px;
}

.search-empty-results {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 80%;
  color: #555;
}

.search-result-list {
  height: 0;
  flex: 1;
  overflow: auto;
}
.search-section > .search-result-list {
  width: calc(100% + 16px);
  margin-right: -16px;
}
.search-result-chapter {
  padding-right: 16px;
}
.chapter-title {
  font-size: 16px;
  font-weight: 600;
  padding: 8px 0;
  &.current {
    color: var(--theme-color);
  }
}
.current-tag {
  margin-left: 6px;
  font-size: 12px;
  font-weight: 500;
}
.chapter-result-list {
  margin-bottom: 8px;
}
.chapter-result-item {
  display: flex;
  align-items: center;
  padding: 8px 12px;
  font-size: 16px;
  color: #555;
  background: var(--card-bg-color);
  border-radius: 4px;
  letter-spacing: 0.5px;
  &:deep(mark) {
    text-decoration: none;
    color: var(--theme-color);
  }
}
.chapter-result-item + .chapter-result-item {
  margin-top: 12px;
}
</style>
