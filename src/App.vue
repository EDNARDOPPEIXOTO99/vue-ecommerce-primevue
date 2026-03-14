<template>

<div class="p-8 bg-white dark:bg-gray-900 min-h-screen">

<div class="flex justify-between mb-6">

<h1 class="text-3xl font-bold dark:text-white">
🛒 Vue E-commerce
</h1>

<Button
label="Dark Mode"
icon="pi pi-moon"
@click="toggleDark"
/>

</div>

<div class="grid grid-cols-1 lg:grid-cols-3 gap-8">

<!-- PRODUTOS -->
<div class="lg:col-span-2">

<h2 class="text-xl font-semibold mb-4 dark:text-white">
Produtos
</h2>

<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">

<ProductCard
v-for="product in products"
:key="product.id"
:product="product"
@add-to-cart="addToCart"
/>

</div>

</div>

<!-- CARRINHO -->
<div>

<div class="flex justify-between items-center mb-4">

<h2 class="text-xl font-semibold dark:text-white">
Carrinho
</h2>

<Button
v-if="cart.length"
label="Limpar"
icon="pi pi-trash"
severity="danger"
text
@click="clearCart"
/>

</div>

<!-- EMPTY -->

<div v-if="cart.length === 0" class="text-gray-500">
Seu carrinho está vazio 🛒
</div>

<!-- LISTA -->

<div v-else>

<div
v-for="item in cart"
:key="item.id"
class="flex justify-between items-center mb-4 gap-3"
>

<div class="w-40">

<p class="font-semibold dark:text-white">
{{ item.name }}
</p>

<p class="text-sm text-gray-500">
R$ {{ item.price }}
</p>

</div>

<InputNumber
v-model="item.quantity"
showButtons
:step="1"
:min="1"
class="w-24"
/>

<p class="font-bold dark:text-white w-24">
R$ {{ item.price * item.quantity }}
</p>

<Button
icon="pi pi-times"
severity="danger"
text
@click="removeItem(item.id)"
/>

</div>

<hr class="my-4">

<p class="text-lg font-bold text-right dark:text-white">
Total: R$ {{ cartTotal }}
</p>

</div>

</div>

</div>

</div>

</template>

<script lang="ts">

import ProductCard from "./components/ProductCard.vue"

import InputNumber from "primevue/inputnumber"
import Button from "primevue/button"

export default {

components:{
ProductCard,
InputNumber,
Button
},

data(){
return{

products:[
{ id:1,name:"Notebook Gamer",description:"Notebook potente para jogos",price:4500 },
{ id:2,name:"Mouse Gamer",description:"Mouse RGB alta precisão",price:250 },
{ id:3,name:"Teclado Mecânico",description:"Switch blue mecânico",price:500 },
{ id:4,name:"Monitor 144Hz",description:"Monitor gamer ultra rápido",price:1800 }
],

cart:[] as any[]

}
},

computed:{

cartTotal(){

return this.cart.reduce((total:any,item:any)=>{

return total + item.price * item.quantity

},0)

}

},

methods:{

toggleDark(){

document.documentElement.classList.toggle("dark")

},

addToCart(product:any){

const existing=this.cart.find((p:any)=>p.id===product.id)

if(existing){

existing.quantity++

}else{

this.cart.push({
...product,
quantity:1
})

}

},

removeItem(id:number){

this.cart=this.cart.filter((item:any)=>item.id!==id)

},

clearCart(){

this.cart=[]

}

}

}

</script>
