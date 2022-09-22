# vue-router란?
- 최근 개발되는 웹애플리케이션은 SPA 구조
- SPA는 여러 화면을 하나의 페이지 안에서 제공하면서 화면을 별도로 로딩하지 않음
  - 화면마다 고유 식별자로 화면을 렌더링
  - 고유 식별자로 사용하기 가장 적절한 정보는 URI
- vue-router를 통해 사용자가 요청한 URI 경로에 따라 다른 화면이 렌더링 되도록 함
- 지원 기능
  - 중첩된 경로, 뷰 매핑
  - 컴포넌트 기반 라우팅
  - 트랜지션 효과 적용 가능
  - 히스토리 모드와 해시 모드 사용 가능
  - 쿼리스트링, 파라미터, 와일드 카드 사용하여 라우팅 가능

# vue-router 기초
- Vue-CLI를 이용해 프로젝트 생성
```
vue init webpack-simple routertest
cd routertest
npm install
```
- webpack-simple 템플릿엔 vue-router 패키지가 참조되어 있지 않기 때문에 npm install 명령어로 추가
```
npm install —save vue-router
```

- Home.vue
```vue
<template>
  <div>
      <h1>Home</h1>
  </div>
</template>
<script>
export default {
  name : "home"
}
</script>
```

- About.vue
```vue
<template>
  <div>
      <h1>About</h1>
  </div>
</template>
<script>
export default {
  name : "about"
}
</script>
```

- Contacts.vue
```vue
<template>
  <div>
    <h1>Contacts</h1>
  </div>
</template>
<script>
export default {
  name : "contacts"
}
</script>
```

- App.vue
  - vue-router를 import
  - Router 객체를 생성하면서 각 경로별로 보여줄 컴포넌트 매핑
  - `<router-view></router-view>`에는 URI 경로에 따라 매핑한 컴포넌트가 나타남
  - `<router-link></router-link>`는 메뉴로 이동할 수 있는 하이퍼링크 생성
```vue
<template>
<div>
  <div class="header">
    <h1 class="headerText">(주)OpenSG</h1>
    <nav>
      <ul>
        <li>
          <router-link to="/home">Home</router-link>
        </li>
        <li>
          <router-link to="/about">About</router-link>
        </li>
        <li>
          <router-link to="/contacts">Contacts</router-link>
        </li>
      </ul>
    </nav>
  </div>

  <div class="container">
    <router-view></router-view>
  </div>
</div>
</template>
<script>
import Home from './components/Home.vue';
import About from './components/About.vue';
import Contacts from './components/Contacts.vue';
import VueRouter from 'vue-router';
const router = new VueRouter({
  routes : [
    { path:'/', component: Home },
    { path:'/home', component: Home },
    { path:'/about', component: About },
    { path:'/contacts', component: Contacts }
  ]
})
export default {
  name : 'app',
  router
}
</script>
<style>
@import url("https://cdn.bootcss.com/bootstrap/3.3.5/css/bootstrap.css");
.header { background-color:aqua; padding: 10px 0px 0px 0px; }
.headerText { padding: 0px 20px 0px 20px; } 
ul { list-style-type: none; margin: 0; padding: 0;
    overflow: hidden; background-color: purple;  }
li { float: left; }
li a { display: block; color: yellow; text-align: center;
    padding: 14px 16px; text-decoration: none;  }
li a:hover { background-color: aqua; color:black; }
</style>
```

- main.js
  - Vue.use() 메서드로 vue-router를 애플리케이션에서 사용할 수 있도록 함.
```javascript
import Vue from 'vue'
import App from './App.vue'
import VueRouter from 'vue-router';

Vue.use(VueRouter);

new Vue({
  el: '#app',
  render: h => h(App)
})
```

- 실행 결과
  - Vue devtools를 통해서 $route 속성을 이용해 params, query, fullPath 등을 확인 가능
  - 직접 URI를 입력해 화면 전환
  - 해시 기반 라우팅이기 때문에 브라우저의 URI가 `http://localhost:8080/#/contacts` 같은 형태