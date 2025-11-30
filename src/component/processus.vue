<template>

    <section class="principale" id="process">
        <h1 class="first">Notres processus de creation </h1> 
        <p>Comment nous travaillons pour concrétiser votre projet</p>
            <section class="secondaire">

                <div class="dive" v-for="element in process">
                    <h1 class='number'>{{ element.number }}</h1>
                    <h2>{{ element.title }}</h2>
                    <p class="p">{{ element.messages  }}</p>
                </div>


            </section>

    </section>

</template>

<style scoped>


.dive
{
    background-color: #222020;
    margin: 20px;
    width: 350px;
    height:220px ;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    border-radius: 15px;
    padding:10px;
    transition: 0.3s;
}
.dive:hover
{
    scale: 1.04;
}
.number
{
    background-color: rgb(58, 188, 140);
    border-radius: 100%;
    padding: 20px 30px;
    font-size: 30px;
    margin: 15px 0;
}
.dive h2 
{
    color:white;
}

.p
{
    text-align: center;
}

.principale
{
    display: flex;
    min-height: 50vh;
    flex-direction: column;
    align-items: center;
    padding: 30px;
    background-color: black;
}
.secondaire
{
    display: flex;
    justify-content: center;
    align-items: center;   
    flex-wrap: wrap;
    width: 100%;

}

.first
{
    color: white;
    font-size: 35px ;
    margin:25px;
    text-align: center;
}
p
{
    color: #999c97;
    font-size: 20px;
    margin: 20px;
    text-align: center;
}

</style>

<script>

export default 
{
    data()
    {
        return{
            process:[
                {
                    number:"1",
                    title:"Consultation",
                    messages:"Nous échangeons sur vos besoins et objectifs",
                },
                  {
                    number:"2",
                    title:"Conception",
                    messages:"Nous créons une maquette personnalisée de votre site",
                },
                  {
                    number:"3",
                    title:"Développement",
                    messages:"Nous donnons vie à votre site avec les technologies adaptées",
                },  {
                    number:"4",
                    title:"Livraison",
                    messages:"Nous vous formons et mettons votre site en ligne",
                },

            ]
        }
    }
}

</script>