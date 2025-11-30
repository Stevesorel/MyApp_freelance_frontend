<template>
    <section class="principale" id="p">
        <h1>Contact</h1>

            <p>Prêt à démarrer votre projet? Parlons-en !</p>

                <form @submit.prevent = "register">
                        <input type="text" v-model="Name" id="name" placeholder="Votre nom">
                        <input type="email" v-model="Email" id="email" placeholder="votre email">
                        <input type="number" v-model="Telephone" id="telephone" placeholder="votre telephone whatsapp ex : +237 650536195">
                        <select v-model="site" id="site">
                            <option value="autre">autre</option>
                            <option value="vitrine">Vitrine</option>
                            <option value="e-commerce">e-commerce</option>
                            <option value="site-sur-mesure">Site sur Mesure</option>
                        </select>
                         <textarea v-model="Description" id="" placeholder="Decrivez votre projet"></textarea>
                        <input type="submit">

                        <p v-if="result.message">{{ result.message }}</p>
                        <p v-if="result.error">{{ result.error }}</p>
                
                </form>
    </section>
   

</template>

<script> 

export default{

    data()
    {
        return {
            Name:"",
            Email:"",
            Telephone:"",
            site:"",
            Description:"",
            result:""
        }
    },
    methods:
    {
        async register(){
            const res = await fetch("http://localhost:3000/api/auth/register",{
                method:"POST",
                headers:{"Content-Type":"application/json"},
                body:JSON.stringify({
                    name:this.Name,
                    email:this.Email,
                    telephone:this.Telephone,
                    site:this.site,
                    description:this.Description
                }),
                credentials:"include"
            })
            this.result = await res.json()
        }
    }
}

</script>

<style scoped>


input[type="submit"]
{
    width: 150px;
    height: 50px;
    background-color: rgb(69, 76, 69);
    color: white;
    transition: 0.3s;
}

input[type="submit"]:hover
{
    background-color: green;
}

.principale
{
    min-height: 50vh;
    display: flex;
    align-items: center;
    flex-direction: column;
    background-color: #282626;
    width:100%;
}
h1
{
    text-align: center;
    font-size: 40px;
    margin: 20px 0;
    color: rgb(246, 251, 255);
}
p
{
    margin:25px 0;
    font-size: 20px;
    color: #777;
}

select
{
    border-radius: 6px;
    font-size: 20px;
    outline: 0;
    padding: 10px;
    background-color: rgba(219, 232, 232, 0.744);

}
form
{
    margin: 30px;
    display: grid;
    gap: 30px;
    width: 500px;
}
form input
{
    font-size: 20px;
    padding: 15px;
    border-radius: 6px;
    outline: 0;
    border: none;
    background-color: rgba(219, 232, 232, 0.744);
}
textarea
{
    resize: none;
    height: 200px;
    padding: 20px;
    font-size: 20px;
    border-radius: 6px;
    outline: 0;
    background-color: rgba(219, 232, 232, 0.744);
}
.sec
{
    background-color: red;
    width: 100%;
    display: flex;
    justify-content: center;
    align-items: center;
}
@media screen and (max-width:550px) 
{
    form
    {
        justify-content: center;
    }
    
    

}
</style>