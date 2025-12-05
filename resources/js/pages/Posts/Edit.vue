<script setup lang="ts">
import AppLayout from '@/layouts/AppLayout.vue';
import InputError from '@/components/InputError.vue';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Button } from '@/components/ui/button';
import { type BreadcrumbItem } from '@/types';
import { Head, Link, useForm} from '@inertiajs/vue3';



const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Edit',
        href: '/post/edit',
    },
];
const prop= defineProps({
    post: Object
});

const form = useForm({
    title: prop.post.title,
    body: prop.post.body,
  
});



function submit() {
    form.put(`/post/${prop.post.id}`),{
        preserveScroll: true,
        onSuccess: () => {
            form.reset();
        },
    };
}
</script>

<template>
    <Head title="Posts" />
    <AppLayout :breadcrumbs="breadcrumbs">
        <div class="flex h-full flex-1 flex-col gap-4 overflow-x-auto rounded-xl p-4"> 
            <div class="w-full flex justify-start mb-4">
                <Link href="/post/" class="inline-flex items-center px-3 py-2 text-xs font-semibold rounded bg-blue-500 text-white">
                    Voltar
                </Link>  
            </div>        
            <form @submit.prevent="submit">
                <div class="grid gap-2">
                    <Label for="title">Title</Label>
                   <Input
                        id="title"
                        type="title"
                        class="mt-1 block w-full"
                        name="title"
                        v-model="form.title"
                        required
                        autocomplete="title"
                        placeholder="Email address"
                    />
                </div>          
                <div class="grid gap-2">
                    <Label for="title">Body</Label>
                   <textarea
                        id="body"
                        class="mt-1 block w-full"
                        name="body"
                        v-model="form.body"
                        required
                        autocomplete="body"
                        placeholder="Digite aqui seu conteudo"
                        
                    ></textarea>
                    <InputError class="mt-2" :message="form.errors.title" />
                </div> 
                <div class="flex items-center gap-4 mt-4">
                    <Button>
                        Update
                    </Button>
                
                </div>
            </form>
        </div>
    </AppLayout>
</template>
