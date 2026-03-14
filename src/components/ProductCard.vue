<template>

<Card class="shadow-lg rounded-xl">

<template #title>
{{ product.name }}
</template>

<template #content>

<p class="text-gray-600 mb-2">
{{ product.description }}
</p>

<p class="font-bold text-lg mb-3">
R$ {{ product.price }}
</p>

<Button
label="Adicionar ao Carrinho"
icon="pi pi-shopping-cart"
@click="addToCart"
/>

</template>

</Card>

</template>

<script lang="ts">

import { defineComponent, PropType } from "vue"
import Card from "primevue/card"
import Button from "primevue/button"

interface Product {
id:number
name:string
description:string
price:number
}

export default defineComponent({

props:{
product:{
type:Object as PropType<Product>,
required:true
}
},

components:{
Card,
Button
},

methods:{

addToCart(){
this.$emit("add-to-cart", this.product)
}

}

})

</script>
