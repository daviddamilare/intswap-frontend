<template>
    <div class="main-layout">
        <div class="grid">
            <div class="side right">
                <div class="top"></div>
            </div>
            <div class="main">
                <headerLayout/>
                <router-view></router-view>
            </div>
            <div class="side left">
                <div class="top"></div>
            </div>
        </div>
    </div>
</template>

<script setup>
import headerLayout from '@/components/header.vue';
</script>


<style scoped>
.grid {
    display: grid;
    grid-template-columns: 80px auto 80px;
}
.right {
    border-right: 1px solid rgba(255, 255, 255, 0.4);
}
.left {
    border-left: 1px solid rgba(255, 255, 255, 0.4);
}
.top {
    height: 81px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.4);
}

@media screen and (max-width: 1050px) {
    .side {
        display: none;
    }
    .grid {
        grid-template-columns: auto;
    }
    .right {
        border-right: none;
    }
    .left {
        border-left: none;
    }
}
</style>