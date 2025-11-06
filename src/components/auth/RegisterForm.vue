<template>
  <div class="form-container">
    <form @submit.prevent="register">
      <h3>Register Account</h3>

      <label for="firstName">First Name</label>
      <input type="text" id="firstName" placeholder="Lionel" v-model="firstName" />

      <label for="lastName">Last Name</label>
      <input type="text" id="lastName" placeholder="Messi" v-model="lastName" />

      <label for="country">Country</label>
      <input type="text" id="country" placeholder="Argentina" v-model="country" />

      <label for="address">Address</label>
      <input type="text" id="address" placeholder="Rosario 123" v-model="address" />

      <label for="email">Email</label>
      <input type="email" id="email" placeholder="example@peru.com" v-model="email" />

      <label for="password">Password</label>
      <input type="password" id="password" placeholder="Password" v-model="password" />

      <button type="submit">Register</button>

      <div class="social">
        <div class="go"><i class="fab fa-google"></i> Google</div>
        <div class="fb"><i class="fab fa-facebook"></i> Facebook</div>
      </div>
    </form>
  </div>
</template>

<script>
import { Notify } from 'quasar'

export default {
  name: 'RegisterForm',
  data() {
    return {
      firstName: '',
      lastName: '',
      country: '',
      address: '',
      email: '',
      password: '',
    }
  },
  methods: {
    register() {
      const endpointURL = '/api/user/signup'
      const userData = {
        FirstName: this.firstName,
        LastName: this.lastName,
        Country: this.country,
        Address: this.address,
        Email: this.email,
        Password: this.password,
      }

      console.log('📤 Enviando al backend:', userData)

      this.$api
        .post(endpointURL, userData)
        .then((response) => {
          console.log('✅ Registro exitoso:', response.data)
          Notify.create({
            type: 'positive',
            message: '✅ Registro exitoso. Bienvenido ' + this.firstName,
            position: 'top',
          })
          setTimeout(() => this.$router.push('/login'), 2000)
        })
        .catch((error) => {
          console.error('❌ Error en el registro:', error.response?.data || error)
          Notify.create({
            type: 'negative',
            message: '❌ Ocurrió un error: ' + (error.response?.data?.message || error.message),
            position: 'bottom',
          })
        })
    },
  },
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;600&display=swap');

/* ✅ Fondo oscuro dentro del contenedor, no en el body */
.form-container {
  background-color: #080710;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  font-family: 'Poppins', sans-serif;
}

/* ✅ Cajita del formulario */
form {
  width: 400px;
  background-color: rgba(255, 255, 255, 0.13);
  border-radius: 10px;
  backdrop-filter: blur(10px);
  border: 2px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 0 40px rgba(8, 7, 16, 0.6);
  padding: 50px 35px;
  color: #fff;
  box-sizing: border-box;
}

form h3 {
  font-size: 32px;
  font-weight: 600;
  text-align: center;
  margin-bottom: 20px;
}

label {
  display: block;
  margin-top: 20px;
  font-weight: 500;
}

input {
  display: block;
  width: 100%;
  height: 45px;
  margin-top: 8px;
  border-radius: 5px;
  border: none;
  padding: 0 10px;
  background-color: rgba(255, 255, 255, 0.07);
  color: #fff;
  font-size: 15px;
}

::placeholder {
  color: #ddd;
}

button {
  margin-top: 30px;
  width: 100%;
  background-color: #fff;
  color: #080710;
  padding: 14px;
  font-size: 18px;
  font-weight: 600;
  border-radius: 5px;
  cursor: pointer;
  border: none;
}

button:hover {
  background-color: #ddd;
}

.social {
  margin-top: 25px;
  display: flex;
  justify-content: space-between;
}

.social div {
  width: 48%;
  border-radius: 5px;
  padding: 10px;
  text-align: center;
  background-color: rgba(255, 255, 255, 0.27);
  color: #eaf0fb;
  cursor: pointer;
}

.social div:hover {
  background-color: rgba(255, 255, 255, 0.47);
}

.social i {
  margin-right: 5px;
}

/* 🔹 Responsivo */
@media (max-width: 450px) {
  form {
    width: 90%;
    padding: 40px 25px;
  }

  form h3 {
    font-size: 26px;
  }
}
</style>
