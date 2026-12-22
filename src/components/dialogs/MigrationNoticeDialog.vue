<template>
    <Dialog v-model:open="visible">
        <DialogContent>
            <DialogHeader>
                <DialogTitle>{{ t('migration_notice.title') }}</DialogTitle>
            </DialogHeader>
            <div class="space-y-3 text-sm">
                <p>{{ t('migration_notice.description') }}</p>
                <p>{{ t('migration_notice.manual') }}</p>
            </div>
            <DialogFooter>
                <Button variant="secondary" @click="visible = false">{{ t('migration_notice.dismiss') }}</Button>
                <Button @click="openExternalLink(releasesUrl)">{{ t('migration_notice.download') }}</Button>
            </DialogFooter>
        </DialogContent>
    </Dialog>
</template>

<script setup>
    import { ref } from 'vue';
    import { useI18n } from 'vue-i18n';
    import { Button } from '@/components/ui/button';
    import { Dialog, DialogContent, DialogFooter, DialogHeader, DialogTitle } from '@/components/ui/dialog';
    import { openExternalLink } from '@/shared/utils';

    import { GITHUB_RELEASES_URL as releasesUrl } from '@/shared/constants/settings';

    const visible = ref(true);
    const { t } = useI18n();
</script>
