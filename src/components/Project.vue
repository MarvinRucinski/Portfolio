<script>
import { trackEvent } from '../utils/analytics'
import { getDarkModeMediaQuery, getInitialDarkMode, resolveThemeAsset } from '../utils/themeAssets'

export default {
    props: {
        title: String,
        subtitle: String,
        shortDescription: String,
        longDescription: String,
        technologies: Array,
        images: Array,
        icon: [String, Object],
        iconClass: String,
        summary: String,
        customHtml: String,
        links: Array,
        backlink: Object
    },
    data() {
        return {
            isDarkMode: getInitialDarkMode(),
            darkModeMediaQuery: null,
        }
    },
    computed: {
        projectIconConfig() {
            return resolveThemeAsset(this.icon, {
                isDarkMode: this.isDarkMode,
                basePath: 'media/'
            });
        }
    },
    mounted() {
        this.darkModeMediaQuery = getDarkModeMediaQuery();

        if (!this.darkModeMediaQuery) {
            return;
        }

        this.darkModeMediaQuery.addEventListener('change', this.onDarkModeChange);
    },
    beforeUnmount() {
        this.darkModeMediaQuery?.removeEventListener('change', this.onDarkModeChange);
    },
    methods: {
        onDarkModeChange(event) {
            this.isDarkMode = event.matches;
        },
        getTechnologyIconConfig(technologyName) {
            return resolveThemeAsset(data.iconsSrc[technologyName], {
                isDarkMode: this.isDarkMode,
                basePath: 'media/technologies/'
            });
        },
        onCardClick(navigate) {
            trackEvent('portfolio_select_project', {
                project_title: this.title || 'unknown',
                project_subtitle: this.subtitle || ''
            });
            navigate();
        },
        onBacklinkClick() {
            trackEvent('portfolio_open_project_link', {
                project_title: this.title || 'unknown',
                link_name: 'card_backlink',
                link_domain: new URL(this.backlink.url).hostname
            });
        }
    }
}
</script>
<script setup>
import data from './Data.vue'
</script>

<template>
    <router-link custom :to="'/' + title + '-' + (subtitle || '') + '/details'" v-slot="{ navigate }">
        <div :id="title" class="card" role="link" @click="onCardClick(navigate)">

            <div class="header">
                <header>
                    <img class="icon" :class="[iconClass, projectIconConfig.className]" v-if="projectIconConfig.src" :src="projectIconConfig.src" :style="projectIconConfig.style" />
                    <div>
                        <h3>{{ title }}</h3>
                        <h4>{{ subtitle }}</h4>
                    </div>
                </header>
                <div class="technologies">
                    <img class="technology" v-for="tech in technologies?.slice().reverse()" :title="tech" :alt="tech"
                        :src="getTechnologyIconConfig(tech).src" :style="getTechnologyIconConfig(tech).style" :class="getTechnologyIconConfig(tech).className" :key="tech"/>
                </div>
            </div>
            <!-- <img class="main-image" v-if="images" :src="'media/' + images[0]"/> -->
            <p v-if="shortDescription" class="shortDescription">{{ shortDescription }}</p>
            <a v-if="backlink" class="backlink" :href="backlink.url" target="_blank" rel="noopener" @click.stop="onBacklinkClick">{{ backlink.label }} ↗</a>
            <!-- {{ summary }} -->
        </div>
    </router-link>
</template>

<style scoped>
.card {
    width: calc(100% - 20px);
    background-color: var(--color-background-mute);
    border-radius: 15px;
    margin: 10px;
    padding: 20px;
    font-size: 12pt;
    cursor: pointer;
}

@media (min-width: 830px) {
    .card {
        width: calc(50% - 20px);
    }
}

.card h3 {
    font-size: 16pt;
    font-weight: 600;
}

.card .header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 15px;
}

.card header {
    display: flex;
    align-items: center;
    gap: 20px;
}

.card .main-image {
    max-width: 100%;
    max-height: 400px;
}

.card .icon {
    width: 60px;
    border-radius: 3px;
}

.card .icon.app {
    background-color: white;
    border-radius: 25%;
}

.card .icon.shadow {
    box-shadow: 0 0 5px rgb(73, 73, 73);
}

.card .icon.dark {
    background-color: rgb(0, 0, 0);
}

.card .icon.inset {
    padding: 3px;
}

.card .technologies {
    display: flex;
    gap: 5px;
    flex-wrap: wrap-reverse;
    flex-direction: row-reverse;
    max-width: 40%;
}

.card .technology {
    height: 30px;
    max-width: 75px;
    object-fit: contain;
}

.card p.shortDescription {
    font-size: 13pt;
    font-weight: 500;
    margin: 10px 0 0;
}

.card a.backlink {
    display: inline-block;
    margin-top: 8px;
    font-size: 12pt;
    font-weight: 600;
    color: rgb(0, 151, 189);
}

.card a.backlink:hover {
    text-decoration: underline;
}

a {
    text-decoration: none;
    color: var(--color-text);
}
@media screen and (max-width: 500px) {
    .card .icon {
        width: 40px;
    }
    .card h3 {
        font-size: 12pt;
        font-weight: 600;
    }
    .card h4 {
        font-size: 10pt;
        font-weight: 500;
    }
    .card p.shortDescription {
        font-size: 10pt;
        font-weight: 500;
    }
    .card .technology {
        height: 20px;
        max-width: 50px;
    }
}
</style>