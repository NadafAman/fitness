<script setup>
    defineProps({
        handleChangeDisplay: Function
    })
</script>

<template>
    <div>
        <section id= "welcome">
            <div class="benifits">
                <h2>compleat if u wana</h2>
                <div>
                    <p>Follow a simple program with proven reasults</p>
                    <p>Get fit strong and healthy</p>
                    <p>Learn moer about gym training and technique</p>
                </div>
            </div>
            <div>
                <h3>
                    The training plan
                </h3>
                <p>The training plan follows a structure known as the <strong>Bro Split</strong>.</p>
                <h5>
                    <i>Push &rarr; Pull &rarr; Legs &rarr; Repeat</i>
                </h5>
            </div>
            <div class="card challenge">
                <h3 > your challenge</h3>
                <p>compleat all the workouts and track your progress along the way </p>
                <p>Do you accept</p>
                <button @click="()=> handleChangeDisplay">Begin &rarr; </button>

            </div>


        </section>
    </div>

</template>
<style scoped>
    #welcome,
    .challenge,
    .benefits {
        display: flex;
        flex-direction: column;
    }

    #welcome {
        gap: 1.5rem;
    }

    .benefits {
        gap: 0.5rem;
    }

    .challenge {
        gap: 0.25rem;
    }

    @media (min-width: 640px) {
        #welcome {
            gap: 2rem;
            padding: 1rem 0;
        }

        .benefits {
            gap: 1rem;
        }
    }
</style>
