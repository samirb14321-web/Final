
<template>
  <div>

  
    <LoginPage
      v-if="!isLoggedIn"
      @login-success="handleLoginSuccess"
    />

    
    <div v-else>

      <button class="logout" @click="logout">
        Logout
      </button>

      <MyHeader
        bookName="Game of Thrones"
        authorName="George RR Martin"
      />

      <BookBox :books="books" />

    </div>

  </div>
</template>

<script>

import MyHeader from './components/MyHeader.vue';
import BookBox from './components/BookBox.vue';
import LoginPage from './components/LoginPage.vue';

export default {
  name: 'App',

  components: {
    MyHeader,
    BookBox,
    LoginPage
  },

  data() {
    return {
      books: [],
      isLoggedIn: false
    };
  },

  methods: {

    handleLoginSuccess(books) {
      this.books = books;
      this.isLoggedIn = true;
    },

    logout() {
      this.isLoggedIn = false;
      this.books = [];
    }

  }
};

</script>

<style>

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Montserrat', sans-serif;
}

.logout {
  display: block;
  width: 100px;
  margin: 15px 15px 15px auto;
  padding: 10px;
  background: #dc3545;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

</style>
