<!-- options api -->
<!-- <script>
import {createApp} from 'vue';
    export default{
    data:function(){
        return{
            name:'',
        };
    },
    methods:{
        setName:function(e){
            this.name=e.target.value;
        },
    }
};
</script>
<template>
    <section id="events">
        <input type="text" v-on:input="setName">
        <p>name is: {{ name }}</p>
    </section>
</template> -->

<!-- compostion api -->
<!-- <script setup>
import {ref} from 'vue';
const name=ref('');
function setName(e){
name.value=e.target.value;
}
</script>
<template>
    <input type="text" v-on:input="setName">
        <p>name is: {{ name }}</p>
</template> -->



<!-- option api -->
<!-- <script>
import {createApp} from 'vue';
export default{
    data: function(){
        return {
            name:'',
        };
    },
    methods:{
        setName:function(e,lastName){
            this.name=e.target.value + ' '+lastName;
        }
    }
}
</script>
<template>
    <input type="text" v-on:input="setName($event,'Rana')">
    <p>Name is: {{ name }}</p>
</template> -->

<!-- composition api -->
<!-- <script setup>
import {ref} from 'vue';
const name=ref('');
const setName=(event,lastName)=>{
    name.value=event.target.value+' '+lastName;
}
</script>
<template>
    <input type="text" v-on:input="setName($event,'Rana')">
    <p>Name is: {{ name }}</p>
</template> -->

<!-- event handler prevent submit
<template>
    <form @submit.prevent="">
        <input type="text" name="" id="">
        <button>submit</button>
    </form>
</template> -->


<!-- v-bind
<script setup>
import {ref} from 'vue';
const url=ref('https://www.gearbrain.com/media-library/skyscanner-review-app.jpg?id=18478695&width=1200&height=800&quality=50&coordinates=512%2C0%2C5%2C0');
</script>
<template>
<img v-bind:src="url" alt="">
</template> -->


<!-- <script setup>
import {ref} from 'vue';
const counter=ref(0);
function add(){
    counter.value++;
}
function subtract(){
    counter.value--;
}
</script>
<template>
    <button v-on:click.left="add">Add</button>
    <button v-on:click.right="subtract">Subtract</button>
    <p>Result: {{ counter }}</p>
</template> -->

<!-- event modifier for key events -->
<!-- <script setup>
import {ref} from 'vue';
const email=ref('');
const finalEmail=ref('');
const setEmail=(event)=>{
    email.value=event.target.value;
}
const confirmEmail=(event)=>{
    finalEmail.value=email.value;
}
function del(){
    finalEmail.value=finalEmail.value.slice(0,-1);
}
</script>
<template>
    <form v-on:submit.prevent="">
        <input type="text" v-on:input="setEmail" v-on:keyup.enter="confirmEmail" v-on:keydown.backspace.delete="del">
        <p>email id is:{{ finalEmail }}</p>
        <button>submit</button>
    </form>
</template> -->
<script setup>
import {ref,computed} from 'vue';
const firstName=ref('shivangi');
const lastName=ref('rana');
const fullName=computed(()=>{
    return firstName.value +' '+ lastName.value;
})
</script>
<template>
<p>{{ fullName }}</p>
</template>
