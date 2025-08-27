<template>
    <div class="footer">

        <div class="bottom-head">
            <div class="profile">
                <div class="dp">
                    <img src="../assets/profile.jpg"/>
                </div>
                <div class="name">Daviddameel</div>
            </div>
            <div class="powered">Powered By Intuition</div>
        </div>
        <div class="note">
            Note: This is in testnet mode, therefore token are in faucet and not real 
            commodities to be purchase or sold, you can only claim token or be given,
            do not buy a faucet from anyone. Beware of scam and report any activities 
            that fit that case to the discord channel. Faucet can be claimed not bought. 
            Keep building.
        </div>
    </div>
</template>

<style scoped>
    .footer {
        display: flex;
        flex-direction: column;
        gap: 10px;
    }
    .bottom-head {
        display: flex;
        align-items: center;
        gap: 15px;
    }
    .profile {
        display: flex;
        align-items: center;
        gap: 10px;
        background-color: rgba(255, 255, 255, 0.2);
        border-radius: 10px;
        padding: 5px 10px;
    }
    .dp {
        width: 30px;
        height: 30px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        overflow: hidden;
        border: 2px solid white;
    }
    .dp img {
        width: 100%;
    }
    .name {
        font-weight: 500;
    }
    .powered {
        font-weight: 600;
    }

    .note {
        font-size: 14px;
        line-height: 23px;
        opacity: .6;
    }
</style>