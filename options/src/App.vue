<script>
  export default {
    data() {
      return {
        channel: "Sudo의 채널",
        subscribe: 1000,
        like: false,  // true or false
        sports: ["축구", "야구", "농구"],
        count: 0,
      };
    },
    methods: {
      greeting() {
        alert("안녕하세요! " + this.channel + "입니다.");
      },
      greeting2(username) {
        return "안녕하세요! " + username + "님!";
      },
      toggleLike() {
        this.like = !this.like;
      },
    },
  }
</script>

<template>
  <h1>채널명: {{ channel }}</h1>
  <h2>구독자수: {{ subscribe }}</h2>
  <h3>{{ "오늘의 행운의 수: " + Math.ceil(Math.random() * 45) }}</h3>
  <!-- <h1 v-text="channel"></h1> -->
  <p v-if="like">좋아요 눌러주세요!</p>
  <p v-else>싫어요가 눌렸습니다ㅠㅠ</p>
  <button v-on:click="toggleLike">좋아요 toggle</button>
  <ul>
    <li v-for="(sport, idx) in sports">{{idx+1}}-{{ sport}}</li>
  </ul>

  <h2>{{"count: " + count }}</h2>
  <button v-on:click="count++">증가</button>&nbsp;
  <button v-on:click="count--">감소</button>&nbsp;
  <button v-on:mouseover="count=0">초기화</button>
  <br><br>
  <button v-on:click="greeting">인사하기</button>
  <h2>{{ greeting2('우영우') }}</h2>
</template>

<style>

</style>
