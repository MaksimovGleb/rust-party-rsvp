<script setup lang="ts">
import { Head } from '@inertiajs/vue3';

import RustArtwork from '../welcome/RustArtwork.vue';

defineProps<{
    laravelVersion: string;
}>();

const steps = [
    'Создайте вечеринку: дата, место и описание',
    'Разошлите приглашения гостям',
    'Следите, кто ответил «приду», а кто нет',
];
</script>

<template>
    <Head title="Party RSVP" />

    <div
        class="flex min-h-screen flex-col items-center bg-[#FDFDFC] p-6 text-[#1b1b18] lg:justify-center lg:p-8 dark:bg-[#0a0a0a]"
    >
        <div
            class="flex w-full items-center justify-center opacity-100 transition-opacity duration-750 lg:grow starting:opacity-0"
        >
            <main
                class="group flex w-full max-w-[335px] flex-col-reverse rounded-lg shadow-[0px_1px_2px_rgba(0,0,0,0.04),0px_12px_32px_-12px_rgba(0,0,0,0.1)] lg:max-w-4xl lg:flex-row dark:shadow-none"
            >
                <div
                    class="relative z-10 flex-1 rounded-br-lg rounded-bl-lg bg-white p-6 pb-6 text-[13px] leading-[20px] shadow-[inset_0px_0px_0px_1px_rgba(26,26,0,0.16)] lg:rounded-tl-lg lg:rounded-br-none lg:px-20 lg:pt-14 lg:pb-10 dark:bg-[#161615] dark:text-[#EDEDEC] dark:shadow-[inset_0px_0px_0px_1px_#fffaed2d]"
                >
                    <p class="mb-6 text-[18px] leading-none font-semibold text-zinc-900 dark:text-[#EDEDEC]">
                        Party RSVP
                    </p>

                    <h1 class="mb-1 font-medium">Приглашения на вечеринки</h1>
                    <p class="mb-2 text-[#706f6c] dark:text-[#A1A09A]">
                        Соберите друзей и узнайте заранее,
                        <br />
                        кто придёт на праздник.
                    </p>

                    <ul class="mb-4 flex flex-col lg:mb-6">
                        <li
                            v-for="(step, index) in steps"
                            :key="step"
                            class="relative flex items-center gap-4 py-2 before:absolute before:left-[0.4rem] before:border-l before:border-[#e3e3e0] dark:before:border-[#3E3E3A]"
                            :class="[
                                index === 0 ? 'before:top-1/2' : 'before:top-0',
                                index === steps.length - 1 ? 'before:bottom-1/2' : 'before:bottom-0',
                            ]"
                        >
                            <span class="relative bg-white py-1 dark:bg-[#161615]">
                                <span
                                    class="flex h-3.5 w-3.5 items-center justify-center rounded-full border border-[#e3e3e0] bg-[#FDFDFC] shadow-[0px_0px_1px_0px_rgba(0,0,0,0.03),0px_1px_2px_0px_rgba(0,0,0,0.06)] dark:border-[#3E3E3A] dark:bg-[#161615]"
                                >
                                    <span class="h-1.5 w-1.5 rounded-full bg-[#dbdbd7] dark:bg-[#3E3E3A]" />
                                </span>
                            </span>
                            <span>{{ step }}</span>
                        </li>
                    </ul>

                    <p class="mt-6 text-[#706f6c] lg:mt-8 dark:text-[#A1A09A]">
                        Работает на Laravel Rust v{{ laravelVersion }}
                    </p>
                </div>

                <div
                    class="relative -mb-px aspect-[335/364] w-full shrink-0 overflow-hidden rounded-t-lg lg:mb-0 lg:-ml-px lg:aspect-auto lg:w-[438px] lg:rounded-t-none lg:rounded-r-lg"
                >
                    <RustArtwork />
                    <div
                        class="pointer-events-none absolute inset-x-0 bottom-0 z-20 h-14 bg-gradient-to-t from-black/35 via-black/10 to-transparent lg:inset-x-auto lg:inset-y-0 lg:left-0 lg:h-auto lg:w-16 lg:bg-gradient-to-r"
                    />
                    <div
                        class="pointer-events-none absolute inset-0 z-20 rounded-t-lg shadow-[inset_0px_0px_0px_1px_rgba(26,26,0,0.16),inset_0px_0px_32px_rgba(0,0,0,0.28)] lg:rounded-t-none lg:rounded-r-lg dark:shadow-[inset_0px_0px_0px_1px_#fffaed2d,inset_0px_0px_32px_rgba(0,0,0,0.35)]"
                    />
                </div>
            </main>
        </div>
    </div>
</template>
