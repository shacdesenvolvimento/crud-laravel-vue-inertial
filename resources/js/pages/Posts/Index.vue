<script setup lang="ts">
import AppLayout from '@/layouts/AppLayout.vue';
import { dashboard } from '@/routes';
import { type BreadcrumbItem } from '@/types';
import { Head, Link, useForm } from '@inertiajs/vue3';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Posts',
        href: '/posts',
    },
];

const props= defineProps({
    posts: Array
});

const form= useForm();

function deleteItem(id) {
   if(confirm("Are you want delete this post?")){
        form.delete(`/post/${id}`),{
        preserveScroll: true,
        }
   }
}

</script>

<template>
    <Head title="Posts" />

    <AppLayout :breadcrumbs="breadcrumbs">
        <div
            class="flex h-full flex-1 flex-col gap-4 overflow-x-auto rounded-xl p-4"
        > 
        <div class="w-full flex justify-start mb-4">
  <Link href="/post/create" class="inline-flex items-center px-3 py-2 text-xs font-semibold rounded bg-blue-500 text-white">
    Criar
  </Link>
  
</div>
        
       <div class="overflow-x-auto rounded-lg border border-gray-200">
  <table class="min-w-full divide-y divide-gray-200">
    <thead class="bg-gray-50">
      <tr>
        <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase">ID</th>
        <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase">Título</th>
        <th class="px-4 py-2 text-left text-xs font-medium text-gray-500 uppercase">Status</th>
        <th class="px-4 py-2 text-right text-xs font-medium text-gray-500 uppercase">Ações</th>
      </tr>
    </thead>

    <tbody class="divide-y divide-gray-200 bg-white">
      <tr v-for="post in posts">
        <td class="px-4 py-2">{{post.id}}</td>
        <td class="px-4 py-2">{{post.title}}</td>
        <td class="px-4 py-2">
          <span class="inline-flex items-center px-2 py-1 text-xs font-semibold rounded bg-green-100 text-green-800">
            {{post.body}}
          </span>
        </td>
        <td class="px-4 py-2 text-right">
          <Link :href="`post/${post.id}/edit`" class="text-blue-600 hover:text-blue-900 mr-3">Editar</Link>
          <button class="text-red-600 hover:text-red-900" @click="deleteItem(post.id)">Excluir</button>
        </td>
      </tr>
    </tbody>
  </table>
</div>

          
        </div>
    </AppLayout>
</template>
