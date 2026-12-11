<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useRealTimeSessionsStore } from '../../stores/realTimeSessions'
import { fetchApiCall } from '../../utils/api'
import { useConfigurationStore } from '../../stores/configuration'

const realTimeSessionsStore = useRealTimeSessionsStore()
const currentSession = realTimeSessionsStore.currentSession
const configurationStore = useConfigurationStore()

const sessionId = currentSession.id

const emits = defineEmits(['thumbnailsFetched'])

// make this into a carousel (future)
const thumbnails = ref([])
const e91Thumbnails = ref([])
const e45Thumbnails = ref([])
const displayedThumbnails = ref([])
let pollingInterval = null
let previousThumbnailCount = null
let activeThumbnailKey = null

const updateThumbnails = (results, reductionLevel, previousThumbnailsById) => {
  return results
    .filter(result => {
      const source = `${result.basename || ''} ${result.url || ''}`
      return source.includes(reductionLevel) && source.includes('thumbnail')
    })
    .map(result => {
      const previousThumbnail = previousThumbnailsById.get(result.id)

      return previousThumbnail && previousThumbnail.key === result.key
        ? previousThumbnail
        : {
            id: result.id,
            key: result.key,
            url: result.url
          }
    })
    .sort((a, b) => a.id - b.id)
}

const getChangedThumbnails = (thumbnails, previousThumbnailsById) => {
  return thumbnails.filter(
    thumbnail => {
      const previousThumbnail = previousThumbnailsById.get(thumbnail.id)

      return !previousThumbnail || previousThumbnail.key !== thumbnail.key
    }
  )
}

const displayThumbnailWhenLoaded = (thumbnail) => {
  if (!thumbnail) return

  const latestE45Key = thumbnail.key
  const currentThumbnail = displayedThumbnails.value[displayedThumbnails.value.length - 1]
  if (latestE45Key === (currentThumbnail && currentThumbnail.key) || activeThumbnailKey === latestE45Key) return

  activeThumbnailKey = latestE45Key
  const image = new Image()

  image.onload = () => {
    if (activeThumbnailKey !== latestE45Key) return

    // Display the new thumbnail once it has loaded successfully
    // and update the displayed thumbnails list so that the DOM doesn't have a bunch of image elements for old thumbnails
    displayedThumbnails.value = [
      ...displayedThumbnails.value.slice(-1),
      thumbnail
    ]
    activeThumbnailKey = null
  }

  image.onerror = () => {
    if (activeThumbnailKey === latestE45Key) {
      activeThumbnailKey = null
    }
  }

  image.src = thumbnail.url
}

let demoCounter = 0
const getThumbnails = async () => {
  if (configurationStore.demo) {
    // simulate one new thumbnail every 15s until exposureCount
    demoCounter = Math.min(demoCounter + 1, realTimeSessionsStore.exposureCount)
    thumbnails.value = Array(demoCounter).fill('')
    emits('thumbnailsFetched', demoCounter)
    return
  }
  await fetchApiCall({
    url: configurationStore.thumbnailArchiveUrl + `thumbnails/?observation_id=${sessionId}&size=large`,
    method: 'GET',
    successCallback: (data) => {
      const previousE91Thumbnails = e91Thumbnails.value
      const previousE45Thumbnails = e45Thumbnails.value
      const previousE91ThumbnailsById = new Map(
        previousE91Thumbnails.map(thumbnail => [thumbnail.id, thumbnail])
      )
      const previousE45ThumbnailsById = new Map(
        previousE45Thumbnails.map(thumbnail => [thumbnail.id, thumbnail])
      )

      e91Thumbnails.value = updateThumbnails(data.results, 'e91', previousE91ThumbnailsById)
      e45Thumbnails.value = updateThumbnails(data.results, 'e45', previousE45ThumbnailsById)
      const thumbnailCount = Math.max(e91Thumbnails.value.length, e45Thumbnails.value.length)
      const nextThumbnails = Array.from({ length: thumbnailCount }, (_, index) => {
        return e91Thumbnails.value[index] || e45Thumbnails.value[index]
      })

      thumbnails.value = nextThumbnails

      const changedE91Thumbnails = getChangedThumbnails(e91Thumbnails.value, previousE91ThumbnailsById)
      const changedE45Thumbnails = getChangedThumbnails(e45Thumbnails.value, previousE45ThumbnailsById)
      // e91 takes precedence over e45 when determining which thumbnail to display next
      // but if another go command is requested, then the new e45s will show
      const thumbnailToDisplay = changedE91Thumbnails[changedE91Thumbnails.length - 1] || changedE45Thumbnails[changedE45Thumbnails.length - 1]
      if (thumbnailToDisplay) {
        displayThumbnailWhenLoaded(thumbnailToDisplay)
      }

      if (previousThumbnailCount !== nextThumbnails.length) {
        previousThumbnailCount = nextThumbnails.length
        emits('thumbnailsFetched', nextThumbnails.length)
      }
    },
    failCallback: console.error
  })
}

onMounted(() => {
  getThumbnails()
  const intervalMs = configurationStore.demo ? 15000 : 1000
  pollingInterval = setInterval(getThumbnails, intervalMs)
})

onUnmounted(() => {
  clearInterval(pollingInterval)
})

</script>

<template>
    <div class="thumbnail-stack">
      <img
        v-for="(thumbnail, index) in displayedThumbnails"
        :key="thumbnail.key"
        :src="thumbnail.url"
        :class="{ 'newest-thumbnail': index === displayedThumbnails.length - 1 }"
      />
    </div>
</template>

<style scoped>
.thumbnail-stack {
  position: relative;
  display: inline-block;
}

.thumbnail-stack img {
  display: block;
  max-width: 100%;
}

.thumbnail-stack img:not(:first-child) {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.thumbnail-stack .newest-thumbnail {
  z-index: 10;
}
</style>
