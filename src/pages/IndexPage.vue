<template>
  <q-page class="page-container flex flex-center ">
    <div class="main">
     <div class="div1">
        REGISTER NOW
      </div>
      <div class="div2">
        Already have account? <u>Login here</u>
      </div>
      <div class="div3"> Name
        <input class="input"
        value="Enter your name here" />
      </div>
      <div class="div3"> Email
        <input class="input"
        value="Enter your email here" />
      </div>
      <div class="div4"> Password
        <input class="input"
        value="Create Password" />
      </div>
      <div class="div4"> Password
        <input class="input"
        value="Re-enter password" />
      </div>
      <div class="div5">component</div>
      <div>
        <button class="button" type="button">REGISTER</button>
      </div> 
      <div >
          <img
            class="image"
            alt="Quasar logo"
            src="~assets/05352d43c29cb74718631fcce17b9055260c23dc.png"
          >
      </div>
    
    </div>
  </q-page>
</template>

<script setup>

</script>
<style scoped lang="scss">
.page-container {
  position: relative;
}
.main {
  width: 700px;
  height: 424px;
  background-color: #E1EBFF;
}
.image { 
  margin-left: 270px;
  margin-top: -300px;
  position: absolute;
}
.input {
  width: 221px;
  height: 17px;
  border: none;
  margin-left: 29px;
}
.button {
  width: 100px;
  height: 25px;
  color: white;
  background-color: #034778;
  width: 100;
  opacity: 1;
  border-radius: 5px;
  margin-left: 128px;
  margin-top: 3px;
}
.div1 {
width: 130px;
height: 19px;
margin-top: 95px;
margin-left: 93px;
font-family: Cabin;
font-weight: 700;
font-style: Bold;
font-size: 16px;
line-height: 100%;
letter-spacing: 0%;
}
.div2{
width: 169;
height: 19;
margin-left: 93px;
angle: 0 deg;
opacity: 1;
font-family: Cabin;
font-weight: 400;
font-style: Regular;
font-size: 12px;
leading-trim: NONE;
line-height: 100%;
letter-spacing: 0%;
font-family: Cabin;
font-weight: 400;
font-style: Regular;
font-size: 12px;
leading-trim: NONE;
line-height: 100%;
letter-spacing: 0%;
text-decoration-style: solid;
text-decoration-offset: 0%;
text-decoration-thickness: 0%;
}
.div3{
width: 31;
height: 15;
margin-top: 15px;
margin-left: 47px;
angle: 0 deg;
opacity: 1;
font-family: Cabin;
font-weight: 700;
font-style: Bold;
font-size: 12px;
leading-trim: NONE;
line-height: 100%;
letter-spacing: 0%;
}
.div3 input{
  margin-left: 50px;
  position: absolute;
}
.div5 {
  margin-top: 2px;
  margin-left: 130px;
  color: purple;
  font-size: 8px;
}
.div4{
width: 31;
height: 15;
margin-top: 15px;
margin-left: 47px;
angle: 0 deg;
opacity: 1;
font-family: Cabin;
font-weight: 700;
font-style: Bold;
font-size: 12px;
leading-trim: NONE;
line-height: 100%;
letter-spacing: 0%;
}

</style>

