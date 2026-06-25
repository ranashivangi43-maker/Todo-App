<script setup>
import {ref,reactive} from 'vue';
const name=ref('');
const email=ref('');
const password=ref('');
const error=reactive({
    name:'',
    email:'',
    password:''
});
const validateForm=()=>{
    let isValid=true;
    if(!name.value.trim()){
        error.name='Name is required.';
        isValid=false;
    }
    else if(name.value.trim().length<=3){
        error.name='Name must contain 3 letters.';
        isValid=false;
    }
    else{
        error.name='';
    }
    if(!email.value.includes('@')){
        error.email='Invalid email address';
        isValid=false;
    }
    else{
        error.email='';
    }
    if(password.value.length<=4){
        error.password='Password must be of 4 character';
        isValid=false;
    }
    else{
        error.password='';
    }
    return isValid;
}
function submitForm(){
    if(validateForm()){
        alert("success");
    }
else{
    alert("in valid");
}
}

</script>
<template>
  <div class="min-h-screen flex items-center justify-center bg-gray-50 px-4 py-12">
    <div class="max-w-md w-full space-y-6 bg-white p-8 rounded-xl shadow-md border border-gray-100">
      
      <!-- Heading -->
      <div class="text-center">
        <h2 class="text-3xl font-extrabold text-gray-900">Welcome Back</h2>
        <p class="mt-2 text-sm text-gray-500">Please sign in to your account</p>
      </div>

      <!-- Form Elements -->
      <form @submit.prevent="submitForm" class="space-y-4">
        
        <!-- Name Input Group -->
        <div class="flex flex-col gap-1.5">
          <label for="name" class="text-sm font-semibold text-gray-700">Name</label>
          <input 
            type="text" 
            id="name" 
            v-model="name"
            class="px-4 py-2.5 bg-gray-50 border border-gray-300 rounded-lg text-gray-900 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 transition-all"
          >
          <p v-if="error.name" class="text-xs text-red-500 mt-0.5">{{ error.name }}</p>
        </div>

        <!-- Email Input Group -->
        <div class="flex flex-col gap-1.5">
          <label for="email" class="text-sm font-semibold text-gray-700">Email Address</label>
          <input 
            type="email" 
            id="email" 
            v-model="email"
            class="px-4 py-2.5 bg-gray-50 border border-gray-300 rounded-lg text-gray-900 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 transition-all"
          >
                    <p v-if="error.email" class="text-xs text-red-500 mt-0.5">{{ error.email }}</p>

        </div>

        <!-- Password Input Group -->
        <div class="flex flex-col gap-1.5">
          <label for="password" class="text-sm font-semibold text-gray-700">Password</label>
          <input 
            type="password" 
            id="password" 
            v-model="password"
            class="px-4 py-2.5 bg-gray-50 border border-gray-300 rounded-lg text-gray-900 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 transition-all"
          >
                    <p v-if="error.password" class="text-xs text-red-500 mt-0.5">{{ error.password }}</p>

        </div>

        <!-- Submit Button -->
        <div class="flex justify-center">
            <button 
          type="submit" 
          class="w-1/2 mt-2 px-4 py-3 bg-indigo-600 hover:bg-indigo-700 text-white font-medium rounded-lg text-sm transition-colors shadow-sm focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-indigo-500 "
        >
          Login
        </button> 
        </div>
      </form>

    </div>
  </div>
</template>
