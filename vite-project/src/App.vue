<script setup>
import HelloWorld from './components/HelloWorld.vue'
import { useForm, SubmitHandler } from "react-hook-form"

  const {
    register,
    handleSubmit,
    watch,
    formState: { errors },
  } = useForm<Inputs>()
  const onSubmit: SubmitHandler<Inputs> = (data) => console.log(data)

  console.log(watch("example")) // watch input value by passing the name of it



</script>

<template>
  <div>
    
  </div>
 
</template>

<style scoped>


</style>
