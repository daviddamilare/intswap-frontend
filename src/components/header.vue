<template>
    <div class="header">
        <div class="logo"><span>INT</span>SWAP</div>
        <div class="menu">
            <div class="item a">Home</div>
            <div class="item">Swap</div>
            <div class="item">Game</div>
            <div class="item">Stake</div>
            <div class="btn">Connect Wallet</div>
        </div>
    </div>
</template>

<script setup>

</script>

<style scoped>
.header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid rgba(255, 255, 255, 0.4);
    padding: 20px;
}
.logo {
    font-size: 25px;
}
.logo span {
    font-weight: 800;
}
.menu {
    display: flex;
    align-items: center;
    gap: 50px;
}
.item {
    opacity: .6;
}
.a {
    opacity: 1;
}
.btn {
    background-color: white;
    color: #000;
    padding: 12px 30px;
    font-size: 14px;
    font-weight: 500;
}


@media screen and (max-width: 740px) {
    .item {
        display: none;
    }
}

</style>