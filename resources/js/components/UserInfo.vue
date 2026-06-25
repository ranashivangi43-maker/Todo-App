<!-- <script setup lang="ts">
import { computed } from 'vue';
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar';
import { useInitials } from '@/composables/useInitials';
import type { User } from '@/types';

type Props = {
    user: User;
    showEmail?: boolean;
};

const props = withDefaults(defineProps<Props>(), {
    showEmail: false,
});

const { getInitials } = useInitials();

// Compute whether we should show the avatar image
const showAvatar = computed(
    () => props.user.avatar && props.user.avatar !== '',
);
</script>

<template>
    <Avatar class="h-8 w-8 overflow-hidden rounded-lg">
        <AvatarImage v-if="showAvatar" :src="user.avatar!" :alt="user.name" />
        <AvatarFallback class="rounded-lg text-black dark:text-white">
            {{ getInitials(user.name) }}
        </AvatarFallback>
    </Avatar>

    <div class="grid flex-1 text-left text-sm leading-tight">
        <span class="truncate font-medium">{{ user.name }}</span>
        <span v-if="showEmail" class="truncate text-xs text-muted-foreground">{{
            user.email
        }}</span>
    </div>
</template> -->
<script setup lang="ts">
import { computed } from 'vue';
import { Avatar, AvatarFallback, AvatarImage } from '@/components/ui/avatar';
import { useInitials } from '@/composables/useInitials';
import type { User } from '@/types';

type Props = {
    // 1. Allow user to be User or null at runtime
    user: User | null; 
    showEmail?: boolean;
};

const props = withDefaults(defineProps<Props>(), {
    showEmail: false,
});

const { getInitials } = useInitials();

// 2. Safe optional chaining navigation checks (?.)
const showAvatar = computed(
    () => !!props.user?.avatar,
);
</script>

<template>
    <Avatar class="h-8 w-8 overflow-hidden rounded-lg">
        <!-- 3. Safe checks inside the template bindings -->
        <AvatarImage v-if="showAvatar" :src="props.user?.avatar ?? ''" :alt="props.user?.name ?? ''" />
        <AvatarFallback class="rounded-lg text-black dark:text-white">
            {{ getInitials(props.user?.name ?? '') }}
        </AvatarFallback>
    </Avatar>

    <div class="grid flex-1 text-left text-sm leading-tight">
        <span class="truncate font-medium">{{ props.user?.name ?? 'Loading...' }}</span>
        <span v-if="showEmail && props.user?.email" class="truncate text-xs text-muted-foreground">
            {{ props.user.email }}
        </span>
    </div>
</template>

