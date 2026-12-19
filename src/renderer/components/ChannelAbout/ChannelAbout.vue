<template>
  <div
    class="about"
  >
    <template
      v-if="description"
    >
      <h2>{{ $t("Channel.About.Channel Description") }}</h2>
      <div
        v-safer-html="description"
        class="aboutInfo"
        dir="auto"
      />
    </template>
    <template
      v-if="validJoined || validViews || validVideos || location"
    >
      <h2>{{ $t('Channel.About.Details') }}</h2>
      <table
        class="aboutDetails"
      >
        <tr
          v-if="validJoined"
        >
          <th
            scope="row"
          >
            {{ $t('Channel.About.Joined') }}
          </th>
          <td>{{ formattedJoined }}</td>
        </tr>
        <tr
          v-if="validViews"
        >
          <th
            scope="row"
          >
            {{ $t('Video.Views') }}
          </th>
          <td>{{ formattedViews }}</td>
        </tr>
        <tr
          v-if="validVideos"
        >
          <th
            scope="row"
          >
            {{ $t('Global.Videos') }}
          </th>
          <td>{{ formattedVideos }}</td>
        </tr>
        <tr
          v-if="location"
        >
          <th
            scope="row"
          >
            {{ $t('Channel.About.Location') }}
          </th>
          <td
            dir="auto"
          >
            {{ location }}
          </td>
        </tr>
      </table>
    </template>
    <template
      v-if="safeTags.length > 0"
    >
      <h2>{{ $t('Channel.About.Tags.Tags') }}</h2>
      <ul
        class="aboutTags"
      >
        <li
          v-for="tag in safeTags"
          :key="tag"
          class="aboutTag"
          dir="auto"
        >
          <router-link
            v-if="!hideSearchBar"
            class="aboutTagLink"
            :title="$t('Channel.About.Tags.Search for', { tag })"
            :to="{
              path: `/search/${encodeURIComponent(tag)}`,
              query: searchSettings
            }"
          >
            {{ tag }}
          </router-link>
          <span
            v-else
            class="aboutTagLink"
          >
            {{ tag }}
          </span>
        </li>
      </ul>
    </template>
    <template
      v-if="!hideFeaturedChannels && safeRelatedChannels.length > 0"
    >
      <h2>{{ $t("Channel.About.Featured Channels") }}</h2>
      <FtFlexBox>
        <FtChannelBubble
          v-for="channel in safeRelatedChannels"
          :key="channel.id"
          :channel-id="channel.id"
          :channel-name="channel.name"
          :channel-thumbnail="channel.thumbnailUrl"
        />
      </FtFlexBox>
    </template>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'

import FtChannelBubble from '../../components/FtChannelBubble/FtChannelBubble.vue'
import FtFlexBox from '../../components/ft-flex-box/ft-flex-box.vue'
import { vSaferHtml } from '../../directives/vSaferHtml.js'

import store from '../../store/index'

import { formatNumber, getLocalesWithFallback } from '../../helpers/utils'

const { locale } = useI18n()

const props = defineProps({
  description: {
    type: String,
    default: ''
  },
  joined: {
    type: Number,
    default: 0
  },
  views: {
    type: Number,
    default: null
  },
  videos: {
    type: Number,
    default: null
  },
  location: {
    type: String,
    default: null
  },
  tags: {
    type: Array,
    default: () => []
  },
  relatedChannels: {
    type: Array,
    default: () => []
  }
})

/** @type {import('vue').ComputedRef<boolean>} */
const hideFeaturedChannels = computed(() => {
  return store.getters.getHideFeaturedChannels
})

/** @type {import('vue').ComputedRef<boolean>} */
const hideSearchBar = computed(() => {
  return store.getters.getHideSearchBar
})

/** @type {import('vue').ComputedRef<{ sortBy: string, time: string, type: string, duration: string, features: string[] }>} */
const searchSettings = computed(() => {
  return store.getters.getSearchSettings
})

const safeTags = computed(() => Array.isArray(props.tags) ? props.tags : [])
const safeRelatedChannels = computed(() => (
  Array.isArray(props.relatedChannels) ? props.relatedChannels : []
))
const validJoined = computed(() => (
  Number.isFinite(props.joined) && props.joined > 0
))
const validViews = computed(() => (
  Number.isFinite(props.views) && props.views >= 0
))
const validVideos = computed(() => (
  Number.isFinite(props.videos) && props.videos >= 0
))

const formattedJoined = computed(() => {
  if (!validJoined.value) {
    return ''
  }

  const locales = getLocalesWithFallback(locale.value)
  const timestamp = props.joined < 1e12 ? props.joined * 1000 : props.joined
  const date = new Date(timestamp)

  if (Number.isNaN(date.getTime())) {
    return ''
  }

  return new Intl.DateTimeFormat(locales, { dateStyle: 'long' }).format(date)
})

const formattedViews = computed(() => (
  props.views === null ? '' : formatNumber(props.views)
))
const formattedVideos = computed(() => (
  props.videos === null ? '' : formatNumber(props.videos)
))
</script>

<style scoped src="./ChannelAbout.css" />
