<template>
    <div class="home">
        <div class="main">
            <div class="main-content">
                <div class="item">
                    <div class="image">
                        <img src="../assets/swap.jpg"/>
                    </div>
                    <div class="item-content swap-content">
                        <div class="title">Swap</div>
                        <div class="text">
                            <div>Basic swap on intuition network</div>
                            <div>Transfer from Trust token to other tokens</div>
                        </div>
                        <div class="btn">Swap Token</div>
                    </div>
                </div>
                <div class="item">
                    <div class="image">
                        <img src="../assets/game.jpg"/>
                    </div>
                    <div class="item-content game-content">
                        <div class="title">Game</div>
                        <div class="text">
                            <div>
                                Play card game, if you got what is takes to follow your
                                intuition, who knows?
                            </div>
                        </div>
                        <div class="btn">Play Now</div>
                    </div>
                </div>
                <div class="item">
                    <div class="image">
                        <img src="../assets/stake.jpg"/>
                    </div>
                    <div class="item-content stake-content">
                        <div class="title">Stake</div>
                        <div class="text">
                            <div>
                                Stake into a liquidity pool to increase the token 
                                supply and price
                            </div>
                        </div>
                        <div class="btn">Stake Token</div>
                    </div>
                </div>
            </div>
        </div>
        <div class="bottom">
            <footerLayout/>
        </div>
    </div>
</template>

<script setup>
import footerLayout from '@/components/footer.vue';

</script>

<style scoped>
.home {
    min-height: calc(100vh - 82px);
    display: flex;
    flex-direction: column;
    padding: 20px;
    gap: 20px;
}
.main {
    flex: auto;
    display: flex;
    align-items: center;
    justify-content: center;
}
.main-content {
    max-width: 900px;
    /* width: 100%; */
    /* margin: 0 auto; */
    display: grid;
    /* justify-content: center; */
    gap: 30px;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}
.item {
    /* max-width: 300px; */
}
.image {
    overflow: hidden;
    height: 200px;

    display: flex;
    align-items: center;
    justify-content: center;
}
.image img {
    height: 100%;
}

.item-content {
    position: relative;
    z-index: 1;
    margin-top: -40px;
    padding: 20px;
    padding-top: 40px;
}
.swap-content {
    background-color: #080B12;
    background: linear-gradient(to top, #080B12 80%, transparent);
}
.game-content {
    background-color: #734E2E;
    background: linear-gradient(to top, #734E2E 80%,  transparent);
}
.stake-content {
    background-color: #0F131E;
    background: linear-gradient(to top, #0F131E 80%, transparent);
}
.title {
    font-size: 25px;
    font-weight: 700;
}
.text {
    font-size: 12px;
    opacity: .6;
    margin-bottom: 20px;
    margin-top: 10px;
}
.btn {
    background-color: white;
    color: #000;
    text-align: center;
    padding: 15px;
    font-size: 14px;
    font-weight: 500;
    cursor: pointer;
}



@media screen and (max-width: 950px) {
    .main {
        display: unset;
    }
    .main-content {
        max-width: unset;
    }

    .image img {
        transform: scale(1.2);
    }
}

@media screen and (max-width: 740px) {
    
    .image img {
        width: 100%;
    }
}
</style>