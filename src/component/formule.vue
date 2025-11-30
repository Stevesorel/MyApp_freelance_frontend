
<template>
<section >

    <section id="section1">
              <h1>Nos formules </h1>
              
              <p>Choisissez la solution qui correspond le mieux à vos besoins</p>
              
              <section id="sec">
                <div v-for="element in site" class="card">
                    <div>
                           <h2>{{ element.name  }}</h2>
                    </div>
                   
                    <div>
                            <p>{{ element.conquis }}</p>
                        <strong>  <p>- {{ element.price }}</p></strong>
                        <p>- {{ element.pages }}</p>
                        <p>- {{  element.responsive }}</p>
                        <p>- {{ element.formulaire }}</p>
                        <p v-if="element.panier">- {{ element.panier }}</p>
                        <p v-if="element.admin">- {{ element.admin }}</p>
                        <p v-if="element.reseau"> - {{ element.reseau }}</p>
                        <p v-if="element.seo"> - {{ element.seo }}</p>
                    </div>
                    <div>
                          <button>{{ element.button }}</button>
                    </div> 
                    
                </div>
              </section>
    </section>
</section>

</template>

<script>

 export default
 {
    data()
    {
        return {
            site:[
                {
                    name:" Site Vitrine",
                    conquis:"Parfait pour présenter votre activité",
                    price:"  A partir de 15.000 FCFA",
                    pages:"  5 pages personnalisable",
                    responsive:"Design responsive",
                    formulaire:"Formulaire de contact inclus",
                    seo:"Optimisation SEO",
                    button:"Commander",
                    reseau:"integration des reseau sociaux"
                },
                {
                    name:"Site E-commerce",
                    conquis:"Vendez vos produits en ligne",
                    price:"  A partir de 80.000 FCFA",
                    pages:"  Jusqu'a 20 produits",
                    responsive:"Paiement sécurisé",
                    formulaire:"gestion des stocks",
                    panier:"Panier d'achat",
                    admin:"interface administrateurs",
                    button:"Commander"
                },
                {
                    name: "Site sur Mesure",
                    conquis:"Une solution adaptée à vos besoins",
                    price:"Sur devis",
                    pages:"Developpement personnalise",
                    responsive:"Fonctionnalités avancées",
                    formulaire:"Formation à l'utilisation",
                    panier:"Maintenance incluse 3 mois",
                    admin:"Support technique",
                    button:"Nous contacter"
                },
                
            ]
        }
    }
 }

   
</script>

<style scoped>

        div
        {
            width: 100%;
            padding: 5px;
            display: flex;
            justify-content: center;
            /* align-items: center; */
            flex-direction: column;
        }

    #section1
    {
        display: flex;
        align-items: center;
        padding: 30px;
        font-size:30px;
        background-color: rgb(41, 40, 40);
        min-height: 50vh;
        flex-direction: column;
    }
    p
    {
        font-size: 20px;
        margin: 30px 0;
        color: #777;
    }
    .card
    {
        box-shadow: 0px 0px 5px rgba(0, 0, 0, 0.303) ;
        border-radius: 6px;
        display: flex;
        justify-content: center;
        align-items:start;
        flex-direction: column;
        padding: 10px;
        background-color: black;
        margin: 20px;
        width: 350px;
        transition: 0.3s;
    }
    .card:hover
    {
        scale:1.03;
    }
    .card  div p
    {
        padding: 0;
        margin: 10px ;
        color: rgb(0, 251, 255);
        font-size: 18px;
    }
    .card div h2
    {
        width: 100%;
        background-color: rgb(67, 29, 140);
        text-align: center;
        padding: 10px;
        font-size: 25px;
        margin: 5px 0;
        border-radius: 6px;
        color: white;

    }
    h1
    {
        color: white;
    }
     div button
    {
        align-self: center;
        padding: 10px 30px;
        font-size: 20px;
        margin: 10px 0;
        border-radius: 60px;
        color: rgb(22, 22, 22);
        background-color: rgb(0, 145, 53) ;
        border: none;
    }
    div  button:hover
    {
        transition: 0.3s;
        transform:scale(1.1);
    }
    #sec
    {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        align-items: center;
    }

</style>