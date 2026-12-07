<script setup>
import { ref, watch, defineEmits, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useRealTimeSessionsStore } from '../../stores/realTimeSessions'
import { fetchApiCall } from '../../utils/api'
import { formatToUTC, formatDateTime } from '../../utils/formatTime.js'
import { useConfigurationStore } from '../../stores/configuration'
import { useProposalStore } from '../../stores/proposalManagement.js'
import { useUserDataStore } from '../../stores/userData.js'
import emailjs from '@emailjs/browser'
import LeafletMap from './GlobeMap/LeafletMap.vue'
import ProposalDropdown from '../Global/ProposalDropdown.vue'
import Modal from '../Global/Modal.vue'
import sites from '../../utils/sites.JSON'
import oggFlag from '@/assets/Icons/ogg_flag.png'
import cojFlag from '@/assets/Icons/coj_flag.png'
import tfnFlag from '@/assets/Icons/tfn_flag.svg'
import cptFlag from '@/assets/Icons/cpt_flag.svg'
import elpFlag from '@/assets/Icons/elp_flag.png'
import lscFlag from '@/assets/Icons/lsc_flag.png'

const router = useRouter()
const realTimeSessionsStore = useRealTimeSessionsStore()
const configurationStore = useConfigurationStore()
const proposalStore = useProposalStore()
const userDataStore = useUserDataStore()

const date = ref(null)
const dateStr = computed(() => date.value ? date.value.toDateString() : '')
const startTime = ref(null)
const errorMessage = ref(null)
const selectedSite = ref(null)
const selectedTelescopeSize = ref(null)
const availableTimes = ref({})
const localTimes = ref([])
const selectedProposal = ref()
const timeInterval = 30
const today = ref(new Date())
const oneWeekFromNow = new Date()
oneWeekFromNow.setDate(today.value.getDate() + 7)
const bookingInProgess = ref(null)
const showSupportModal = ref(false)
const supportSubject = ref('Request for realtime observing support')
const supportDescription = ref('')
const supportMessage = ref('')
const selectedProposalData = ref(null)
const hasUnlimitedTime = ref(false)
const realtimeTimeRemaining = ref(0)
const remainingTimeMessage = ref('')
const remainingTimeClass = ref('is-success')
const insufficientRealtimeTime = ref(false)

const updateAllocationStatus = (proposalId) => {
  selectedProposalData.value = proposalStore.proposalsWithRealTimeAllocation.find((proposal) => {
    return proposal.id === proposalId
  })

  hasUnlimitedTime.value = selectedProposalData.value.time_limit === -1

  if (hasUnlimitedTime.value) {
    remainingTimeMessage.value = 'There are no time restrictions on your account'
    remainingTimeClass.value = 'is-success'
    insufficientRealtimeTime.value = false
    return
  }

  const allocation = selectedProposalData.value.time_allocations[0]
  realtimeTimeRemaining.value = allocation.realtime_allocation - allocation.realtime_time_used

  const minutes = Math.floor(realtimeTimeRemaining.value)
  const hours = Math.floor(minutes / 60)
  const remainingMinutes = minutes % 60

  if (hours && remainingMinutes) {
    remainingTimeMessage.value = `${hours} hours ${remainingMinutes} minutes remaining`
  } else if (hours) {
    remainingTimeMessage.value = `${hours} hour${hours === 1 ? '' : 's'} remaining`
  } else {
    remainingTimeMessage.value = `${minutes} minutes remaining`
  }

  if (realtimeTimeRemaining.value < 30) {
    remainingTimeClass.value = 'is-danger'
    insufficientRealtimeTime.value = true
  } else if (realtimeTimeRemaining.value < 60) {
    remainingTimeClass.value = 'is-warning'
    insufficientRealtimeTime.value = false
  } else {
    remainingTimeClass.value = 'is-success'
    insufficientRealtimeTime.value = false
  }
}

const handleProposalSelection = (proposalId) => {
  selectedProposal.value = proposalId
  updateAllocationStatus(proposalId)
}

const sendSupportRequest = async () => {
  supportMessage.value = ''
  showSupportModal.value = false

  try {
    await emailjs.send(
      'service_d7jdnpp',
      'template_f44b2gg',
      {
        subject: supportSubject.value,
        description: supportDescription.value,
        user: userDataStore.username,
        proposal: selectedProposal.value,
        payload: '',
        error: '',
        timestamp: '',
        browser: '',
        os: '',
        email: '',
        site: '',
        store: ''
      },
      'VpdZaTZpic-pUL4GI'
    )
    supportMessage.value = 'Your message has been sent.'
    supportDescription.value = ''
  } catch (error) {
    supportMessage.value = 'Sorry, we could not send your message. Please try again later.'
  }
}

const emits = defineEmits(['timeSelected'])

const telescopeSizeLabels = {
  '0m4': '40 centimeters',
  '1m0': '1 meter',
  '2m0': '2 meters',
  '4m0': '4 meters'
}

// Rounds times from the obs portal to the nearest 30 minutes (for now) because they are in time ranges
function roundToNearestMinutes (date, direction = 'up', minutes = timeInterval) {
  const ms = 1000 * 60 * minutes
  const roundedDate = new Date(Math[direction === 'up' ? 'ceil' : 'floor'](date.getTime() / ms) * ms)
  return roundedDate
}
// Because we get availability in ranges, we need to generate all the 30 minute intervals within those ranges
function generateTimeIntervals (startDate, endDate) {
  const intervals = []
  let current = new Date(startDate)
  while (current < endDate) {
    intervals.push(new Date(current))
    current = new Date(current.getTime() + timeInterval * 60 * 1000)
  }
  return intervals
}
// Processes the telescope availability data from the obs portal
function processTelescopeAvailability (data) {
  const processedData = {}
  // Iterates over the data object to extract the telescope availability ranges
  Object.keys(data).forEach(telescope => {
    // Iterates over the ranges for each telescope
    data[telescope].forEach(range => {
      const start = new Date(range[0])
      const end = new Date(range[1])
      const roundedStart = roundToNearestMinutes(start, 'up', timeInterval)
      const roundedEnd = roundToNearestMinutes(end, 'down', timeInterval)
      // Generates time intervals between the start and end times
      generateTimeIntervals(roundedStart, roundedEnd).forEach(interval => {
        const dateStr = interval.toDateString()
        const time = interval
        // Splits the telescope identifier into size, enclosure, and site
        const [telescopeSize, enclosure, site] = telescope.split('.')
        // Initializes an object for the date if it doesn't exist
        if (!processedData[dateStr]) {
          processedData[dateStr] = {}
        }
        // Initializes an object for the time if it doesn't exist
        if (!processedData[dateStr][time]) {
          processedData[dateStr][time] = { resources: [] }
        }
        // Adds telescope details to the resources array
        processedData[dateStr][time].resources.push({
          site,
          enclosure,
          telescope: telescopeSize,
          telescopeSize: telescopeSize.slice(0, 3)
        })
      })
    })
  })
  // group the available‑times for the selected date by site
  // processedData looks like this:
  // // This is the selected date
  // { Fri Aug 02 2024: {
  // // This is the first time interval
  // Thu Aug 01 2024 11:00:00 GMT-0700 (Pacific Daylight Time): {
  //     "resources": [
  //         {
  //             "site": "coj",
  //             "enclosure": "clma",
  //             "telescope": "0m4a"
  //         },
  //         {
  //             "site": "coj",
  //             "enclosure": "clma",
  //             "telescope": "0m4b"
  //         },
  //         {
  //             "site": "cpt",
  //             "enclosure": "aqwa",
  //             "telescope": "0m4a"
  //         }
  //     ]
  //    },
  // // next time interval
  // Thu Aug 01 2024 11:15:00 GMT-0700 (Pacific Daylight Time): {
  // etc...
  return processedData
}
// Forcefully refreshes the available times for the selected date
// This is used when the user selects a date, then a time, then the map appears
// and they want to change the time but want the same date
const refreshTimes = () => {
  if (date.value) {
    startTime.value = null
    resetSession()
  }
}
const resetSession = () => {
  errorMessage.value = null
  selectedSite.value = null
  selectedTelescopeSize.value = null
  startTime.value = null
  realTimeSessionsStore.currentSessionId = null
}

const blockRti = async () => {
  bookingInProgess.value = true
  // Gets the start and end times for the session
  const start = formatToUTC(startTime.value)
  const startDateTime = new Date(start)
  const endDateTime = new Date(startDateTime.getTime() + timeInterval * 60 * 1000)
  const end = endDateTime.toISOString().split('.')[0] + 'Z'
  let enclosure = null
  let telescope = null
  // The following code is temporary since the user cannot select telescope and enclosure
  // Finds the matching entry in availableTimes
  const dateString = dateStr.value
  // Get the available time entries for the selected date
  const timeEntries = availableTimes.value[dateString]
  if (timeEntries) {
    Object.keys(timeEntries).forEach(timeKey => {
      const timeObj = new Date(timeKey)
      // Checks if the time matches the selected start time
      if (timeObj.getTime() === startDateTime.getTime()) {
        // Gets the resources available at this time
        const resources = timeEntries[timeKey].resources
        // Finds the resource that matches the selected site
        const matchedResource = resources.find(resource => {
          return resource.site === selectedSite.value.site && resource.telescopeSize === selectedTelescopeSize.value
        })
        if (matchedResource) {
          // Gets enclosure and telescope from matchedResource
          enclosure = matchedResource.enclosure
          telescope = matchedResource.telescope
        }
      }
    })
  }
  if (!enclosure || !telescope) {
    bookingInProgess.value = false
    errorMessage.value = 'Failed to find a matching telescope and enclosure for the selected site and time'
    return
  }
  const requestBody = {
    proposal: selectedProposal.value,
    name: `Live-${startDateTime.toISOString().split('T')[0].replace(/-/g, '')}-${selectedSite.value.site}`,
    site: selectedSite.value.site,
    enclosure,
    telescope,
    start,
    end
  }
  await fetchApiCall({
    url: configurationStore.observationPortalUrl + 'realtime/',
    method: 'POST',
    body: requestBody,
    successCallback: bookDate,
    failCallback: (e) => {
      bookingInProgess.value = false
      if (e.non_field_errors && e.non_field_errors[0]?.includes('Not enough realtime')) {
        errorMessage.value = 'This project does not have any live observing credit. Choose another project.'
      } else {
        errorMessage.value = 'Failed to book session. Please select another time'
      }
    }
  })
}

const bookDate = () => {
  if (date.value && startTime.value && selectedSite.value) {
    router.push('/dashboard')
  }
}

const availableTelescopeSizes = computed(() => {
  const dateKey = dateStr.value
  const daySlots = availableTimes.value[dateKey] || {}
  const telescopeSizes = new Set()
  Object.values(daySlots).forEach(({ resources }) => {
    resources.forEach(({ telescopeSize }) => telescopeSizes.add(telescopeSize))
  })
  const telescopeOrder = ['0m4', '1m0', '2m0', '4m0']
  return Array.from(telescopeSizes).sort((a, b) => telescopeOrder.indexOf(a) - telescopeOrder.indexOf(b))
})

const siteTimes = computed(() => {
  const dateKey = dateStr.value
  const daySlots = availableTimes.value[dateKey] || {}
  const groupedSiteTimes = {}
  Object.entries(daySlots).forEach(([timeKey, { resources }]) => {
    resources.forEach(({ site, telescopeSize }) => {
      if (telescopeSize === selectedTelescopeSize.value) {
        if (!groupedSiteTimes[site]) groupedSiteTimes[site] = new Set()
        groupedSiteTimes[site].add(new Date(timeKey).getTime())
      }
    })
  })
  return Object.fromEntries(Object.entries(groupedSiteTimes).map(([site, times]) => [
    site,
    Array.from(times).map(time => new Date(time)).sort((a, b) => a - b)
  ]))
})

function onTelescopeChange () {
  selectedSite.value = null
  startTime.value = null
  errorMessage.value = null
}

function onTimeClick (site, time) {
  selectedSite.value = { site, lat: sites[site].lat, lon: sites[site].lon }
  startTime.value = time
}

async function getAvailableTimes () {
  await fetchApiCall({
    url: configurationStore.observationPortalUrl + 'realtime/availability/',
    method: 'GET',
    successCallback: (responseData) => { availableTimes.value = processTelescopeAvailability(responseData) },
    failCallback: (error) => { console.error('API call failed with error', error) }
  })
}

function displaySiteName (site) {
  if (site) {
    return sites[site]?.name
  } else {
    return 'No site selected'
  }
}

const siteFlag = computed(() => {
  if (selectedSite.value) {
    switch (selectedSite.value.site) {
      case 'ogg':
        return oggFlag
      case 'coj':
        return cojFlag
      case 'tfn':
        return tfnFlag
      case 'cpt':
        return cptFlag
      case 'elp':
        return elpFlag
      case 'lsc':
        return lscFlag
      default:
        return null
    }
  }
  return null
})

// Handles both resetting the session and updating localTimes.value when the date changes
watch(date, (newDate, oldDate) => {
  if (newDate !== oldDate) {
    startTime.value = null
    resetSession()
    const dateStr = newDate.toDateString()
    localTimes.value = Object.keys(availableTimes.value[dateStr] || {}).map(time => new Date(time))
  }
})

onMounted(() => {
  getAvailableTimes()
  if (proposalStore.proposalsWithRealTimeAllocation.length === 1) {
    handleProposalSelection(proposalStore.proposalsWithRealTimeAllocation[0].id)
  }
})

</script>

<template>
    <h2>Book your live observing session</h2>
    <div
      v-if="selectedProposal"
      class="notification allocation-banner"
      :class="remainingTimeClass"
    >
      <template v-if="hasUnlimitedTime">
        There are no time restrictions on your account
      </template>
      <template v-else-if="insufficientRealtimeTime">
        You do not have enough time available on your account to book a real-time session.
        <a class="support-link" href="#" @click.prevent="showSupportModal = true">Contact support</a>
        to request more time.
      </template>
      <template v-else>
        You have {{ remainingTimeMessage }} on your project.
      </template>
    </div>
    <Modal
      :isOpen="showSupportModal"
      title="Contact support"
      :showCloseButton="false"
      @close="showSupportModal = false"
    >
      <div class="field">
        <label class="label" for="support-subject">Subject</label>
        <div class="control">
          <input id="support-subject" v-model="supportSubject" class="input" type="text">
        </div>
      </div>
      <div class="field">
        <label class="label" for="support-description">Message</label>
        <div class="control">
          <textarea
            id="support-description"
            v-model="supportDescription"
            class="textarea"
            rows="5"
          ></textarea>
        </div>
      </div>
      <p v-if="supportMessage">{{ supportMessage }}</p>
      <button
        class="button blue-bg"
        :disabled="!supportDescription"
        @click="sendSupportRequest"
      >
        Send
      </button>
    </Modal>
    <ProposalDropdown
      v-if="!selectedProposal"
      :isItRealTime="true"
      @selectionsComplete="handleProposalSelection"
    />
    <div v-if="selectedProposal && !insufficientRealtimeTime" class="columns">
      <div v-if="selectedProposal" class="column is-one-third">
        <h4 class="section-heading">Select a date and time:</h4>
        <div>
          <VDatePicker
            v-model="date"
            mode="date"
            :min-date="today"
            :max-date="oneWeekFromNow"
            is-required
            @update:model-value="refreshTimes"
            expanded
          />
        </div>
        <div v-if="date" class="field section-heading">
          <h4 class="section-heading" for="live-telescope" >Select a telescope</h4>
          <div class="select">
            <select id="live-telescope" v-model="selectedTelescopeSize" @change="onTelescopeChange">
              <option :value="null"></option>
              <option v-for="size in availableTelescopeSizes" :key="size" :value="size">
                {{ telescopeSizeLabels[size] || size }}
              </option>
            </select>
          </div>
        </div>
        <div v-if="startTime" class="column">
          <div class="card highlight-box">
              <header class="card-header">
                <h4 class="card-header-title">Ready to book?</h4>
              </header>
              <div class="card-content">
                <div class="content">

                  <div class="media">
                    <div class="media-left">
                      <figure class="image" style="max-width:50px">
                        <img
                          :src=siteFlag
                          alt="Flag"
                        />
                      </figure>
                    </div>
                  <div class="media-content">
                  <p class="selected-datetime">
                    <span v-if="selectedSite && !errorMessage">

                      {{ displaySiteName(selectedSite.site) }} selected for
                      <time :datetime=date>{{ formatDateTime(date, { year: 'numeric', month: 'long', day: 'numeric' }) }} at
                      {{ startTime.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) }}</time>
                    </span>
                    <span v-else-if="selectedSite && errorMessage" class="error">{{ errorMessage }}</span>
                  </p>
                  </div>
                  </div>
                <div v-if="!bookingInProgess">
                  <div class="buttons">
                    <button
                      v-if="date && selectedSite"
                      @click="blockRti"
                      class="button blue-bg"
                    >
                      Book
                    </button>
                  </div>
                </div>
                <div v-else>
                  <v-progress-circular indeterminate color="white" model-value="20" class="loading" />
                </div>
              </div>
            </div>
            </div>
          </div>
      </div>
      <div class="column">
        <div v-if="date">
          <div v-if="selectedTelescopeSize" class="map-wrapper">
            <LeafletMap
              :availableTimes="availableTimes"
              :selectedTime="startTime?.toISOString()"
              :highlightedSite="selectedSite?.site"
            />
          </div>
          <div v-for="(times, site) in siteTimes" :key="site" class="site-times">
            <h3>{{ displaySiteName(site) }}</h3>
            <div class="grid">
              <button
                class="button"
                v-for="time in times"
                :key="time.toISOString()"
                :class="{ 'is-selected': startTime && selectedSite?.site === site && time.getTime() === startTime.getTime() }"
                @click="onTimeClick(site, time)"
              >
                {{ time.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
</template>

<style scoped>
.allocation-banner {
  width: fit-content;
  max-width: 100%;
}

.support-link {
  color: inherit;
  text-decoration: underline;
}

.error {
  color: red;
}
.button.is-selected {
  background-color: rgb(77, 170, 233);
  color: white;
}
.map-wrapper {
  position: sticky;
  top: 1rem;
  margin-top: 1.5rem;
  z-index: 1;
  background: white;
}
.section-heading {
  margin-top: 1.5rem;
}
</style>
