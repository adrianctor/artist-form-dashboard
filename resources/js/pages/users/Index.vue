<script setup lang="ts">
import { computed, ref, watch } from 'vue';
import { Head, Link, router, useForm } from '@inertiajs/vue3';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import userRoutes from '@/routes/users';

type ManagedUser = {
    id: number;
    name: string;
    email: string;
    role: string;
    is_active: boolean;
    created_at: string | null;
};

type Props = {
    users: {
        data: ManagedUser[];
        links: Array<{ url: string | null; label: string; active: boolean }>;
    };
    flash: {
        success?: string | null;
        error?: string | null;
    };
};

const props = defineProps<Props>();
const deleteForm = useForm({});

defineOptions({
    layout: {
        breadcrumbs: [
            {
                title: 'Users',
                href: userRoutes.index().url,
            },
        ],
    },
});

function toggleActive(user: ManagedUser): void {
    router.put(
        userRoutes.update({ user: user.id }).url,
        { is_active: !user.is_active },
        { preserveScroll: true },
    );
}

function deleteUser(user: ManagedUser): void {
    if (!window.confirm(`Delete ${user.name}?`)) {
        return;
    }

    deleteForm.delete(userRoutes.destroy({ user: user.id }).url);
}

function formatDate(date: string | null): string {
    return date ? new Date(date).toLocaleDateString() : '—';
}

// Filters live in the URL: refresh, back and pagination all keep them.
function currentParam(key: string): string {
    return new URLSearchParams(window.location.search).get(key) ?? '';
}

const search = ref(currentParam('q'));
const role = ref(currentParam('role'));
const status = ref(currentParam('status'));

const hasFilters = computed(
    () =>
        search.value.trim() !== '' ||
        role.value !== '' ||
        status.value !== '',
);

let searchTimer: ReturnType<typeof setTimeout> | undefined;
let lastApplied = JSON.stringify([
    search.value.trim(),
    role.value,
    status.value,
]);

function applyFilters(): void {
    const params: Record<string, string> = {};
    if (search.value.trim() !== '') params.q = search.value.trim();
    if (role.value !== '') params.role = role.value;
    if (status.value !== '') params.status = status.value;

    const key = JSON.stringify([
        params.q ?? '',
        params.role ?? '',
        params.status ?? '',
    ]);
    if (key === lastApplied) return; // nothing changed — skip the request
    lastApplied = key;

    // Partial reload: only the users prop is re-fetched (small payload),
    // preserveState keeps the input focus/caret while typing.
    router.get(userRoutes.index().url, params, {
        preserveState: true,
        preserveScroll: true,
        only: ['users'],
    });
}

// Debounced search: one request per typing pause, not per keystroke.
watch(search, () => {
    clearTimeout(searchTimer);
    searchTimer = setTimeout(applyFilters, 300);
});

function clearFilters(): void {
    search.value = '';
    role.value = '';
    status.value = '';
    applyFilters();
}
</script>

<template>
    <Head title="Users" />

    <section class="space-y-6">
        <div class="flex items-center justify-between gap-4">
            <div>
                <h1 class="text-2xl font-semibold tracking-tight">Users</h1>
                <p class="text-sm text-muted-foreground">
                    Manage the accounts that can access the dashboard.
                </p>
            </div>
            <Button as-child>
                <Link :href="userRoutes.create().url">Create user</Link>
            </Button>
        </div>

        <div
            v-if="props.flash.success"
            role="status"
            class="rounded-md border border-green-200 bg-green-50 p-3 text-sm text-green-900"
        >
            {{ props.flash.success }}
        </div>
        <div
            v-if="props.flash.error"
            role="alert"
            class="rounded-md border border-red-200 bg-red-50 p-3 text-sm text-red-900"
        >
            {{ props.flash.error }}
        </div>

        <!-- Server-side filters: URL-persisted, debounced search and a
             partial reload of only the users prop (see script). -->
        <div class="flex flex-wrap items-center gap-3">
            <Input
                v-model="search"
                type="search"
                placeholder="Search by name or email"
                aria-label="Search users by name or email"
                class="h-9 w-full sm:w-72"
            />
            <select
                v-model="role"
                aria-label="Filter by role"
                class="h-9 rounded-md border border-input bg-transparent px-3 py-1 text-sm shadow-sm transition-colors focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring"
                @change="applyFilters"
            >
                <option value="">All roles</option>
                <option value="admin">Admin</option>
                <option value="user">User</option>
            </select>
            <select
                v-model="status"
                aria-label="Filter by status"
                class="h-9 rounded-md border border-input bg-transparent px-3 py-1 text-sm shadow-sm transition-colors focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring"
                @change="applyFilters"
            >
                <option value="">All statuses</option>
                <option value="active">Active</option>
                <option value="inactive">Inactive</option>
            </select>
            <Button
                v-if="hasFilters"
                variant="outline"
                size="sm"
                @click="clearFilters"
            >
                Clear
            </Button>
        </div>

        <div class="overflow-x-auto rounded-lg border">
            <table class="w-full text-left text-sm">
                <thead class="border-b bg-muted/50 text-muted-foreground">
                    <tr>
                        <th class="px-4 py-3 font-medium">Name</th>
                        <th class="px-4 py-3 font-medium">Email</th>
                        <th class="px-4 py-3 font-medium">Role</th>
                        <th class="px-4 py-3 font-medium">Status</th>
                        <th class="px-4 py-3 font-medium">Created</th>
                        <th class="px-4 py-3 text-right font-medium">Actions</th>
                    </tr>
                </thead>
                <tbody>
                    <tr
                        v-for="user in props.users.data"
                        :key="user.id"
                        class="border-b last:border-0"
                    >
                        <td class="px-4 py-3 font-medium">{{ user.name }}</td>
                        <td class="px-4 py-3">{{ user.email }}</td>
                        <td class="px-4 py-3">
                            <span class="rounded bg-muted px-2 py-0.5 text-xs font-medium">{{ user.role }}</span>
                        </td>
                        <td class="px-4 py-3">
                            <span
                                class="rounded px-2 py-0.5 text-xs font-medium"
                                :class="user.is_active ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'"
                            >
                                {{ user.is_active ? 'Active' : 'Inactive' }}
                            </span>
                        </td>
                        <td class="px-4 py-3">{{ formatDate(user.created_at) }}</td>
                        <td class="px-4 py-3">
                            <div class="flex justify-end gap-2">
                                <Button as-child variant="outline" size="sm">
                                    <Link :href="userRoutes.edit(user.id).url">Edit</Link>
                                </Button>
                                <Button
                                    variant="outline"
                                    size="sm"
                                    :disabled="deleteForm.processing"
                                    @click="toggleActive(user)"
                                >
                                    {{ user.is_active ? 'Deactivate' : 'Activate' }}
                                </Button>
                                <Button
                                    variant="destructive"
                                    size="sm"
                                    :disabled="deleteForm.processing"
                                    @click="deleteUser(user)"
                                >
                                    Delete
                                </Button>
                            </div>
                        </td>
                    </tr>
                    <tr v-if="props.users.data.length === 0">
                        <td colspan="6" class="px-4 py-8 text-center text-muted-foreground">
                            No users found.
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>

        <nav v-if="props.users.links.length > 3" class="flex flex-wrap gap-2" aria-label="Pagination">
            <Link
                v-for="link in props.users.links"
                :key="link.label"
                :href="link.url ?? '#'"
                :aria-current="link.active ? 'page' : undefined"
                :aria-disabled="!link.url"
                class="rounded border px-3 py-1.5 text-sm"
                :class="{ 'bg-primary text-primary-foreground': link.active, 'pointer-events-none opacity-50': !link.url }"
                v-html="link.label"
            />
        </nav>
    </section>
</template>
