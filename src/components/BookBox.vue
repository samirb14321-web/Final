<template>

<div class ="bookbox">

<div v-for="book of books" :key="book.id">

        <SingleBook :book=book /> 

    </div>
 </div>

</template>

<script>

import SingleBook from './SingleBook.vue';

export default {
    name: 'BookBox',

    props: {
        books: Array
    },

    components: {
        SingleBook
    }
};
</script>

<style scoped>

.bookbox{
    height: 500px;
    margin: 1em;
    padding: 1em;
    border: 2px solid blue;
    text-align: center;
    background: lightskyblue;
}
</style>