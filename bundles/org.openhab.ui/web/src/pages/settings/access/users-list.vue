<template>
  <f7-page class="access-page" @page:afterin="loadUsers">
    <f7-navbar>
      <oh-nav-content
        :title="$t('settings.access.title')"
        :back-link="$t('sidebar.settings')"
        back-link-url="/settings/"
        :f7router
        :actions="[
          {
            id: 'select',
            label: showCheckboxes ? $t('dialogs.done') : t('access.select'),
            icon: { md: 'material:done_all' },
            run: () => toggleCheck()
          }
        ]" />
      <f7-subnavbar v-show="ready" :inner="false">
        <f7-searchbar
          ref="searchbar"
          :custom-search="true"
          @searchbar:search="onSearch"
          @searchbar:clear="onSearchClear"
          :placeholder="t('users.search')"
          :disable-button="!theme.aurora" />
      </f7-subnavbar>
    </f7-navbar>

    <!-- Contextual toolbar (shown when selection is active) -->
    <f7-toolbar v-if="showCheckboxes" class="contextual-toolbar" :class="{ navbar: theme.md }" bottom-ios bottom-aurora>
      <div v-if="!theme.md && selection.length > 0" class="display-flex justify-content-center" style="width: 100%">
        <f7-link
          color="red"
          class="delete display-flex flex-direction-row"
          icon-ios="f7:trash"
          icon-aurora="f7:trash"
          @click="removeSelected">
          {{ t('access.remove') }}
        </f7-link>
      </div>
      <f7-link v-if="theme.md" icon-md="material:close" icon-color="white" @click="toggleCheck()" />
      <div v-if="theme.md" class="title">{{ t('access.selected', { count: selection.length }) }}</div>
      <div v-if="theme.md && selection.length > 0" class="right">
        <f7-link icon-md="material:delete" icon-color="white" @click="removeSelected" />
      </div>
    </f7-toolbar>

    <f7-block class="block-narrow">
      <f7-col>
        <group-box :title="t('users.title')" :description="t('users.description')">
          <template v-if="showCheckboxes && filteredUsers.length" #after-title>
            <f7-link @click="selectDeselectAll" :text="allSelected ? t('access.deselectAll') : t('access.selectAll')" />
          </template>
          <f7-list media-list class="access-users">
            <template v-if="!ready">
              <f7-list-item
                v-for="n in 3"
                :key="n"
                media-item
                class="skeleton-text skeleton-effect-blink"
                title="Name"
                footer="What is allowed" />
            </template>
            <template v-else>
              <f7-list-item
                v-for="user in filteredUsers"
                :key="user.name"
                media-item
                :checkbox="showCheckboxes"
                :checked="isChecked(user.name) ? true : null"
                prevent-router
                @click.ctrl="ctrlClick(user)"
                @click.meta="ctrlClick(user)"
                @click.exact="click(user)"
                :link="`/settings/access/users/${encodeURIComponent(user.name)}`"
                :title="user.name"
                :footer="describeAccess(user)">
                <template #media>
                  <f7-icon :f7="iconOf(user).icon" :color="iconOf(user).color" size="28" />
                </template>
                <template #after>
                  <f7-badge v-if="user.name === userStore.user?.name">{{ t('users.you') }}</f7-badge>
                </template>
              </f7-list-item>
              <f7-list-item v-if="searchQuery && !filteredUsers.length" media-item :title="$t('dialogs.search.nothingFound')" />
              <f7-list-item
                v-if="!showCheckboxes && !searchQuery"
                media-item
                link="/settings/access/add"
                no-chevron
                :subtitle="t('users.add')">
                <template #media>
                  <f7-icon color="green" aurora="f7:plus_circle_fill" ios="f7:plus_circle_fill" md="material:control_point" size="28" />
                </template>
              </f7-list-item>
            </template>
          </f7-list>
        </group-box>

        <group-box v-show="!showCheckboxes" :title="t('access.more')">
          <f7-list media-list>
            <f7-list-item media-item link="/settings/access/sessions/" :title="t('sessions.title')" :footer="t('sessions.description')">
              <template #media><f7-icon f7="device_laptop" color="gray" /></template>
            </f7-list-item>
            <f7-list-item media-item link="/settings/access/tokens/" :title="t('tokens.title')" :footer="t('tokens.description')">
              <template #media><f7-icon f7="lock_shield" color="gray" /></template>
            </f7-list-item>
          </f7-list>
        </group-box>
      </f7-col>
    </f7-block>
  </f7-page>
</template>

<script setup lang="ts">
// --- Constants/Store/Types ---
import { computed, ref } from 'vue'
import type { Router } from 'framework7'
import { f7, theme } from 'framework7-vue'
import { useI18n } from 'vue-i18n'
import { loadLocaleMessages } from '@/js/i18n'
import { client } from '@/api/client.gen'
import { showToast } from '@/js/dialog-promises'
import { useUserStore } from '@/js/stores/useUserStore'

interface UserDTO {
  name: string
  roles: string[]
}

// --- Defines ---
const props = defineProps<{
  f7router: Router.Router
}>()

// --- Composables ---
const userStore = useUserStore()
const { t, mergeLocaleMessage } = useI18n({ useScope: 'local' })
loadLocaleMessages('security', mergeLocaleMessage)

// --- State/Data ---
const ready = ref(false)
const loading = ref(false)
const users = ref<UserDTO[]>([])
const selectedItems = ref<string[]>([])
const showCheckboxes = ref(false)
const searchQuery = ref('')
// set when a reload is asked for while a request is running
let reloadRequested = false

// --- Computed ---
const filteredUsers = computed(() => {
  if (!searchQuery.value) return users.value
  const query = searchQuery.value.toLowerCase()
  return users.value.filter((user) => user.name.toLowerCase().includes(query) || describeAccess(user).toLowerCase().includes(query))
})

const allSelected = computed(() => {
  return filteredUsers.value.length > 0 && filteredUsers.value.every((u) => selectedItems.value.includes(u.name))
})

const selection = computed(() => {
  return filteredUsers.value.map((u) => u.name).filter((name) => selectedItems.value.includes(name))
})

// --- Methods ---
function iconOf({ roles }: UserDTO) {
  if (roles.includes('administrator')) return { icon: 'wrench_fill', color: 'orange' }
  return roles.includes('user') ? { icon: 'house_fill', color: 'blue' } : { icon: 'person_fill', color: 'gray' }
}

function describeAccess({ roles }: UserDTO) {
  if (roles.includes('administrator')) return t('users.access.administrator')
  if (roles.includes('user')) return t('users.access.user')
  return roles.length ? t('users.access.roles', { roles: roles.join(', ') }) : t('users.access.none')
}

async function loadUsers() {
  if (loading.value) {
    // load again once the running request is done, e.g. after users were deleted
    reloadRequested = true
    return
  }
  loading.value = true
  try {
    const response = await client.get({ url: '/auth/users' })
    users.value = ((response.data as UserDTO[]) || []).sort((a, b) => a.name.localeCompare(b.name))
    selectedItems.value = []
    showCheckboxes.value = false
  } catch (error) {
    console.error('Failed to load users:', error)
    showToast(t('users.error.generic'))
  } finally {
    loading.value = false
    ready.value = true
    if (reloadRequested) {
      reloadRequested = false
      void loadUsers()
    }
  }
}

function onSearch(event: { query: string }) {
  searchQuery.value = event?.query || ''
}

function onSearchClear() {
  searchQuery.value = ''
}

function toggleCheck() {
  showCheckboxes.value = !showCheckboxes.value
  if (!showCheckboxes.value) {
    selectedItems.value = []
  }
}

function isChecked(name: string) {
  return selectedItems.value.includes(name)
}

function selectDeselectAll() {
  if (allSelected.value) {
    selectedItems.value = []
  } else {
    selectedItems.value = filteredUsers.value.map((u) => u.name)
  }
}

function click(user: UserDTO) {
  if (showCheckboxes.value) {
    toggleItemCheck(user.name)
  } else {
    props.f7router.navigate(`/settings/access/users/${encodeURIComponent(user.name)}`)
  }
}

function ctrlClick(user: UserDTO) {
  toggleItemCheck(user.name)
  if (!selectedItems.value.length) showCheckboxes.value = false
}

function toggleItemCheck(name: string) {
  if (!showCheckboxes.value) showCheckboxes.value = true
  if (isChecked(name)) {
    selectedItems.value = selectedItems.value.filter((n) => n !== name)
  } else {
    selectedItems.value = [...selectedItems.value, name]
  }
}

function removeSelected() {
  f7.dialog.confirm(t('users.remove.confirm', selection.value.length), t('users.title'), () => {
    doRemoveSelected()
  })
}

async function doRemoveSelected() {
  const dialog = f7.dialog.progress(t('users.remove.progress'))
  let failed = 0

  for (const name of selection.value) {
    try {
      await client.delete({ url: '/auth/users/{userId}', path: { userId: name } })
    } catch {
      failed++
    }
  }

  dialog.close()
  if (failed > 0) {
    showToast(t('users.remove.failed', failed))
  } else {
    showToast(t('users.delete.success'))
  }
  await loadUsers()
}
</script>
