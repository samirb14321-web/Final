<template>

<div :class="book.published ? 'green' : 'red' ">

{{book.title}}
{{book.published}}
{{book.year}}

</div>
</template>

<script>

export default {
    name:'SingleBook',

    props: {
        book: Array
    }
};
</script>

<style scoped>
.green {
    background: green;
}
.red {
    background: red;
}
div {
    border: 2px solid black;
    margin: 1em;
    padding: 1em;
    text-align: center;
}
</style>