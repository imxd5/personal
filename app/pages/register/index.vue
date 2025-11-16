<template>
    <NuxtLayout name="auth">
        <div class="bg-white w-80 h-56 rounded-lg shadow-md p-4 ">
            <span>Page register</span>
            <div class="">
                <input type="text" placeholder="username"  v-model="form.username" class="border-b-2 w-full p-2">
                <input type="text" placeholder="password" v-model="form.password" class="border-b-2 w-full p-2">
            </div>

            <div class="mt-3">
                <button class="bg-green-400 text-white p-1 w-full rounded-md" @click="submit">Register</button>
                <nuxt-link to="/login">
                <button class=" text-black p-1 w-full rounded-md" @click="submit">login</button>
                </nuxt-link>
            </div>

            <div class="">
                {{ data.message }}
            </div>
        </div>
    </NuxtLayout>
</template>

<script>
export default {
    data() {
        form:{
            return {
                form: {
                    username: "",
                    password: ""
                },
                data: ""
            }
        }
    },
    methods:{
       async submit(){
           let url = "http://10.9.0.5:3000/api/register"
           let res = await fetch(url, {
            method: "POST",
            headers:{'Content-Type': 'application/json' },
            body:JSON.stringify(this.form)
           })

           this.data = await res.json()

           if(res.ok){
            this.$router.push('/members')
           }
        },

        check(){
            console.log(this.form);
            
        }
    }
}
</script>