<script setup>
import InputError from '@/Components/InputError.vue';
import InputLabel from '@/Components/InputLabel.vue';
import PrimaryButton from '@/Components/PrimaryButton.vue';
import TextInput from '@/Components/TextInput.vue';
import { Head, Link, useForm } from '@inertiajs/vue3';

defineProps({
    status: {
        type: String,
    },
});

const form = useForm({
    email: '',
});

const submit = () => {
    form.post('/forgot-password');
};
</script>

<template>
    <Head title="Admin Portal - Forgot Password" />

    <div class="min-h-screen bg-gradient-to-br from-slate-50 via-blue-50 to-indigo-50 flex items-center justify-center px-4 sm:px-6 lg:px-8">
        <div class="absolute inset-0 bg-grid-pattern opacity-5"></div>
        <div class="absolute top-0 right-0 w-96 h-96 bg-blue-400 rounded-full mix-blend-multiply filter blur-3xl opacity-20"></div>
        <div class="absolute bottom-0 left-0 w-96 h-96 bg-indigo-400 rounded-full mix-blend-multiply filter blur-3xl opacity-20"></div>

        <div class="relative w-full max-w-md">
            <div class="text-center mb-8">
                <div class="inline-flex items-center justify-center mb-6">
                    <div class="bg-gradient-to-br from-blue-600 to-indigo-600 p-3 rounded-2xl shadow-xl">
                        <img src="/logos/lo.png" class="h-12 w-auto" alt="QSMCore Logo" />
                    </div>
                </div>
                <h1 class="text-3xl md:text-4xl font-bold text-gray-900 mb-2">
                    Forgot your password?
                </h1>
                <p class="text-gray-600">
                    Enter your email and we will send you a link to choose a new one.
                </p>
            </div>

            <div class="bg-white/80 backdrop-blur-md rounded-2xl shadow-2xl p-8 border border-gray-200/50">
                <div v-if="status" class="mb-6 font-medium text-sm text-green-600 bg-green-50 p-3 rounded-lg">
                    {{ status }}
                </div>

                <form @submit.prevent="submit" class="space-y-6">
                    <div>
                        <InputLabel for="email" value="Email Address" class="text-gray-700 font-semibold mb-2" />
                        <TextInput
                            id="email"
                            v-model="form.email"
                            type="email"
                            class="mt-1 block w-full rounded-lg border-gray-300 shadow-sm focus:border-blue-500 focus:ring-blue-500"
                            placeholder="admin@company.com"
                            required
                            autofocus
                            autocomplete="username"
                        />
                        <InputError class="mt-2" :message="form.errors.email" />
                    </div>

                    <PrimaryButton
                        class="w-full bg-gradient-to-r from-blue-600 to-indigo-600 hover:from-blue-700 hover:to-indigo-700 text-white font-bold py-3 rounded-lg shadow-lg hover:shadow-xl transition-all duration-300 transform hover:-translate-y-0.5"
                        :class="{ 'opacity-25': form.processing }"
                        :disabled="form.processing"
                    >
                        <span v-if="!form.processing">Email Password Reset Link</span>
                        <span v-else>Sending...</span>
                    </PrimaryButton>
                </form>

                <div class="mt-6 text-center">
                    <Link
                        href="/login"
                        class="text-sm text-gray-600 hover:text-blue-600 transition-colors"
                    >
                        ← Back to sign in
                    </Link>
                </div>
            </div>

            <div class="mt-8 text-center text-sm text-gray-600">
                <p>&copy; 2025 QSMCore. All rights reserved.</p>
            </div>
        </div>
    </div>
</template>

<style scoped>
.bg-grid-pattern {
    background-image:
        linear-gradient(to right, rgba(0, 0, 0, 0.1) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(0, 0, 0, 0.1) 1px, transparent 1px);
    background-size: 50px 50px;
}
</style>
