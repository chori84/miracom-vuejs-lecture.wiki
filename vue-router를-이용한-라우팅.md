# vue-router란?
- 최근 개발되는 웹애플리케이션은 SPA 구조
- `SPA`는 여러 화면을 하나의 페이지 안에서 제공하면서 화면을 별도로 로딩하지 않음
  - 화면마다 고유 식별자로 화면을 렌더링
  - 고유 식별자로 사용하기 가장 적절한 정보는 URI
- `vue-router`를 통해 사용자가 요청한 URI 경로에 따라 다른 화면이 렌더링 되도록 함
- 지원 기능
  - 중첩된 경로, 뷰 매핑
  - 컴포넌트 기반 라우팅
  - 트랜지션 효과 적용 가능
  - 히스토리 모드와 해시 모드 사용 가능
  - 쿼리스트링, 파라미터, 와일드 카드 사용하여 라우팅 가능

# vue-router 기초
- `Vue-CLI`를 이용해 프로젝트 생성
```
vue init webpack-simple routertest
cd routertest
npm install
```
- `webpack-simple` 템플릿엔 `vue-router` 패키지가 참조되어 있지 않기 때문에 `npm install` 명령어로 추가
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
  - `vue-router`를 `import`
  - `Router` 객체를 생성하면서 각 경로별로 보여줄 컴포넌트 매핑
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
  - `Vue.use()` 메서드로 `vue-router`를 애플리케이션에서 사용할 수 있도록 함.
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
  - `Vue devtools`를 통해서 $route 속성을 이용해 `params, query, fullPath` 등을 확인 가능
  - 직접 URI를 입력해 화면 전환
  - 해시 기반 라우팅이기 때문에 브라우저의 URI가 `http://localhost:8080/#/contacts` 같은 형태

# 동적 라우팅
- 일정한 패턴의 URI 경로를 하나의 컴포넌트에 연결히는 방법
- 실행에 필요한 파라미터 값이 포함된 경우 유용

## 동적 라우팅 예제
- `/contacts` 경로로 요청했을 때, 연락처 명단 출력
- 명단을 클릭하면 `/contacts/{no}` 경로로 요청하여 상세 정보 출력

- ContactList.js
  - 연락처 명단 샘플 데이터
```javascript
var contactlist = {
    contacts : [
        { no:1001, name:'김유신', tel:'010-1212-3331', address:'경주' },
        { no:1002, name:'장보고', tel:'010-1212-3332', address:'청해진' },
        { no:1003, name:'관창', tel:'010-1212-3333', address:'황산벌' },
        { no:1004, name:'안중근', tel:'010-1212-3334', address:'해주' },
        { no:1005, name:'강감찬', tel:'010-1212-3335', address:'귀주' },
        { no:1006, name:'정몽주', tel:'010-1212-3336', address:'개성' },
        { no:1007, name:'이순신', tel:'010-1212-3337', address:'통제영' },
        { no:1008, name:'김시민', tel:'010-1212-3338', address:'진주' },
        { no:1009, name:'정약용', tel:'010-1212-3339', address:'남양주' }
    ]
}

export default contactlist;
```

- Contact.vue 컴포넌트 변경
  - `ContactList` 객체를 참조하여 데이터 사용
  - `v-for` 디렉티브를 사용하여 `<router-link></router-link>`를 만듦
  - 라우터 링크를 클릭하면 `/contacts/:no` 형태로 URI 경로 요청
```vue
<template>
  <div>
    <h1>연락처</h1>
    <div class="wrapper">
        <div class="box" v-for="c in contacts" :key="c.no">
            <router-link v-bind:to="'/contacts/'+c.no">{{c.name}}</router-link>
        </div>
    </div>
  </div>
</template>
<script>
import contactlist from '../ContactList';

export default {
  name : "contacts",
  data : function() {
      return {
          contacts : contactlist.contacts
      }
  }
}
</script>
<style>
.wrapper { background-color:#fff; clear:both; display:table; }
.box { float:left; background-color:aqua; border-radius:5px;
    padding: 10px; margin:3px; text-align:center; font-size:120%;
    width:100px; font-weight:bold; }
a:link, a:visited { text-align:center; text-decoration:none;
    display:inline-block; }
</style>
```

- ContactByNo.vue
  - `ContactList` 객체를 참조해서 데이터 사용
  - `created` 이벤트 훅에서 `this.$route.params.no`로 `/contacts/:no`의 `:no` 위치의 값을 획득하여 `no` 데이터에 할당
  - `contact` 계산형 속성은 `no`에 해당하는 연락처 정보를 필터링하여 리턴
  - `Contact`에서 `ContactByNo`로 컴포넌트가 변경 될 때 마다 Vue 인스턴스가 만들어지기 때문에 `created` 이벤트 훅에서 URI 경로의 `no` 값을 가져올 수 있다.
```vue
<template>
  <div>
    <h1>연락처 상세</h1>
    <div>
        <table class="detail table table-bordered">
            <tbody>
            <tr class="active">
                <td>일련번호</td>
                <td>{{contact.no}}</td>
            </tr>
            <tr class="active">
                <td>이름</td>
                <td>{{contact.name}}</td>
            </tr>
            <tr class="active">
                <td>전화</td>
                <td>{{contact.tel}}</td>
            </tr>
            <tr class="active">
                <td>주소</td>
                <td>{{contact.address}}</td>
            </tr>
            </tbody>
        </table>
    </div>
  </div>
</template>

<script>
import contactlist from '../ContactList';

export default {
    name : 'contactbyno',
    data : function() {
        return {
            no : 0,
            contacts : contactlist.contacts
        }
    },
    created : function() {
        this.no = this.$route.params.no;
    },
    computed : {
        contact : function() {
            var no = this.no;
            var arr = this.contacts.filter(function(item, index) {
                return item.no == no;
            });
            if (arr.length == 1)   return arr[0];
            else   return {};
        }
    }
}
</script>

<style>
table.detail { width:400px; }
</style>
```

- App.vue
  - `ContactByNo.vue` 컴포넌트를 참조
  - `/contacts/:no` 경로인 경우 `ContactByNo.vue` 컴포넌트가 나타날 수 있도록 라우트 설정
```vue
<template>
  .....(변경사항 없음)
</template>
<script>
import Home from './components/Home.vue';
import About from './components/About.vue';
import Contacts from './components/Contacts.vue';
import ContactByNo from './components/ContactByNo.vue';
import VueRouter from 'vue-router';

const router = new VueRouter({
  routes : [
    { path:'/', component: Home },
    { path:'/home', component: Home },
    { path:'/about', component: About },
    { path:'/contacts', component: Contacts },
    { path:'/contacts/:no', component: ContactByNo }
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

<img width="1145" alt="스크린샷 2022-09-22 오후 9 18 45" src="https://user-images.githubusercontent.com/15680131/191744799-74d52131-f533-4e05-8c40-95aa1e4d3145.png">

<img width="1146" alt="스크린샷 2022-09-22 오후 9 19 44" src="https://user-images.githubusercontent.com/15680131/191745050-e57c937b-9e1d-44b9-9fec-be40daca2a07.png">

- 실행 결과
  - URI의 `/contacts/:no`는 `this.$route.params.no` 같이 값 획득
  - `/users?keyword=test` 같은 쿼리 문자열은 `this.$route.query.keyword` 같이 값 획득

# 중첩 라우트
- 하나의 컴포넌트가 다시 하위 컴포넌트를 포함하는 경우 라우팅도 중첩이 가능해야 함

## 중첩 라우트 예제
- `/contacts/:no`를 요청했을 때, 컴포넌트를 전환시켰지만, `Contact.vue` 내부에 `ContactByNo.vue`를 중첩하도록 변경

- App.vue
  - `ContactByNo.vue` 컴포넌트가 `Contact.vue` 컴포넌트 내부의 자식 컴포넌트로 렌더링
  - `/contacts` URI 요청시, `Contacts.vue` 컴포넌트만 렌더링
  - `/contacts/:no` URI 요청시 `Contacts.vue`와 `ContactByNo.vue`를 함께 렌더링
```vue
<template>
  .....(변경사항 없음)
</template>
<script>
.....
const router = new VueRouter({
  routes : [
    { path:'/', component: Home },
    { path:'/home', component: Home },
    { path:'/about', component: About },
    { path:'/contacts', component: Contacts, 
      children : [
        { path : ':no', component : ContactByNo },
      ] 
    }
  ]
})

.....
</script>
<style>
  .....(변경사항 없음)
</style>
```

- Contact.vue
  - `<router-view></router-view>` 컴포넌트를 사용하여 `ContactByNo.vue` 컴포넌트를 렌더링할 수 있도록 함
```vue
<template>
  <div>
    <h1>연락처</h1>
    <div class="wrapper">
        <div class="box" v-for="c in contacts" :key="c.no">
            <router-link v-bind:to="'/contacts/'+c.no">{{c.name}}</router-link>
        </div>
    </div>
    <router-view></router-view>
  </div>
</template>
<script>
.....(변경사항 없음)
</script>
<style>
.....(변경사항 없음)
</style>
```

- ContactByNo.vue
  - 구분선 추가
```vue
<template>
      <div>
        <hr class="divider"></hr>
        <table class="detail table table-bordered">
            <tbody>
            <tr class="active">
                <td>일련번호</td>
                <td>{{contact.no}}</td>
            </tr>
            <tr class="active">
                <td>이름</td>
                <td>{{contact.name}}</td>
            </tr>
            <tr class="active">
                <td>전화</td>
                <td>{{contact.tel}}</td>
            </tr>
            <tr class="active">
                <td>주소</td>
                <td>{{contact.address}}</td>
            </tr>
            </tbody>
        </table>
    </div>
</template>

<script>
import contactlist from '../ContactList';

export default {
  name : 'contactbyno',
  data : function() {
    return { 
        no : 0, 
        contacts : contactlist.contacts 
    };
  },
  created : function() {
    this.no = this.$route.params.no;
  },
  computed : {
    contact : function() {
        var arr = this.contacts.filter((item)=>{
            return item.no == this.no;
        })
        if (arr.length == 1)  return arr[0];
        else return {};
    }
  }
}
</script>

<style>
.divider { height: 3px; margin-left: auto;margin-right: auto;
    background-color:#FF0066; color:#FF0066; border: 0 none; }
table.detail { width:400px; }
</style>
```

<img width="800" alt="스크린샷 2022-09-22 오후 10 02 30" src="https://user-images.githubusercontent.com/15680131/191754150-69003b1d-e1f0-4399-86f0-bf356ca285c7.png">

- 문제점 발생
  - 연락처 명단을 처음 클릭 시 `created` 훅 이벤트가 발생하여 `no` 값을 가져옴
  - 그 이후 명단 클릭 시, 이미 `ContactByNo.vue` 컴포넌트가 생성되어 있기 때문에 `created` 훅 이벤트가 발생하지 않아 `no` 값을 가져오지 못함
  - watch 속성을 이용하여 해결
    - `$route` 속성의 변화 관찰
    - 함수의 인자 `to, from`은 각각 현재의 라우트 객체, 이전의 라우트 객체를 가리킴

- ContactByNo.vue
```vue
<template>
  .....
</template>

<script>
import contactlist from '../ContactList';

export default {
  .....
  created : function() {
    this.no = this.$route.params.no;
  },
  watch : {
    '$route'(to, from) {
        this.no = to.params.no;
    }
  },
  .....
}
</script>

<style>
.....
</style>
```

<img width="1153" alt="스크린샷 2022-09-22 오후 10 09 04" src="https://user-images.githubusercontent.com/15680131/191755609-602952ea-1a58-4542-83c2-81186e6e36e7.png">

# 명명된 라우트
- 라우트 정보에 고유한 이름을 부여
- 복잡한 URI를 부여된 이름으로 간단히 내비게이션 가능
- URI가 변경 되도 이름이 변경 되지 않기 때문에 코드 수정 최소화

- App.vue
  - 라우트 정보에 `name` 속성 추가
  - `router-link`에 `name`을 이용하여 설정
    - `router-link`에 객체를 바인딩하고 있기 때문에 `v-bind`를 이용해 바인딩
```vue
<template>
<div>
  <div class="header">
    <h1 class="headerText">(주) OpenSG</h1>
    <nav>
      <ul>
        <li>
          <router-link v-bind:to="{ name:'home' }">Home</router-link>
        </li>
        <li>
          <router-link v-bind:to="{ name:'about' }">About</router-link>
        </li>
        <li>
          <router-link v-bind:to="{ name:'contacts' }">Contacts</router-link>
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
.....

const router = new VueRouter({
  routes : [
    { path:'/',  component: Home },
    { path:'/home', name:'home', component: Home },
    { path:'/about', name:'about',component: About },
    { path:'/contacts', name:'contacts', component: Contacts, 
      children : [
        { path : ':no', name:'contactbyno', component : ContactByNo },
      ] 
    }
  ]
})

export default {
  router
}
</script>
<style>
  .....
</style>
```
- `name, query, params` 객체를 전달 가능
- 간단한 사례

|전체 URI 경로형태|router-link 예|
|---|---|
|`/contacts/:no`| `<router-link v-bind:to="{ name:'contacts', params: { no:1003 } }">` <br> `......` <br> `</router-link>` <br> `ex) /contacts/1003`|
|`/contacts?pageno=2`|`<router-link v-bind:to="{ name:'contacts', query: { pagan:2 } }">` <br> `.....` <br> `</router-link>` <br> `ex) /contacts?pageno=2`|

- Contacts.vue
  - `params`를 이용하여 변경
```vue
<template>
  <div>
    <h1>연락처</h1>
    <div class="wrapper">
        <div class="box" v-for="c in contacts" :key="c.no">
            <!--<router-link v-bind:to="'/contacts/'+c.no">{{c.name}}</router-link>-->
            <router-link v-bind:to="{ name:'contactbyno', params:{ no:c.no }}">
               {{c.name}}
            </router-link>
        </div>
    </div>
    <router-view></router-view>
  </div>
</template>
.....
```
- 명명된 라우트는 다음에 다루게 될 프로그래밍 방식 라우팅에서도 사용

# 프로그래밍 방식의 라우팅 제어
## 라우터 객체의 `push` 메서드
- 링크 클릭 시, 사용자 확인을 받고 이동하거나 이동하기 전 다른 작업을 수행하는 등 프로그래밍 방식 사용 가능
- `router` 객체의 `push` 메서드 사용
  - `this.$router.push()`
  - `push(location [, completeCallback] [, abortCallback])`
    - `location` : 이동하고자 하는 경로, 필수
    - `completeCallback` : 내비게이션 완료 시 호출, 선택사항
    - `abortCallback` : 내비게이션 취소 시 호출, 선택사항
- 기본 예제
  - 문자열 직접 전달 : `this.$router.push('/home')`
  - 객체 정보로 전달 : `this.$router.push({ path: '/about' })`
  - 명명된 라우트 사용 : `this.$router.push({ name: 'contacts', params: { no: 1002 }})`
  - 쿼리 문자열 전달 : `this.$router.push({ path: '/contacts', query: { pageno: 1, pagesize: 5 }})`

- Contacts.vue
  - `<router-link></router-link>` 대신 `<span>` 작성
  - 클릭 시 `navigate` 메서드 호출
  - `navigate` 메서드에서 사용자 확인을 받은 후 내비게이션
  - 내비게이션 완료 후 콘솔에 이동 완료 메세지 출력
```vue
<template>
  <div>
    <h1>연락처</h1>
    <div class="wrapper">
        <div class="box" v-for="c in contacts" :key="c.no">
            <!--<router-link v-bind:to="'/contacts/'+c.no">{{c.name}}</router-link>-->
            <!--
            <router-link v-bind:to="{ name:'contactbyno', params:{ no:c.no }}">
               {{c.name}}
            </router-link>
            -->
            <span @click="navigate(c.no)" style='cursor:pointer'>[ {{c.name}} ]</span>
        </div>
    </div>
    <router-view></router-view>
  </div>
</template>
<script>
import contactlist from '../ContactList';

export default {
  name : "contacts",
  data : function() {
      return {
          contacts : contactlist.contacts
      }
  },
  methods : {
      navigate(no) {
          if (confirm("상세 정보를 보시겠습니까?")) {
            this.$router.push({ name: 'contactbyno', params: { no: no }}, function() {
                console.log("/contacts/"+ no + " 로 이동 완료!")
            })
          }
      }
  }
}
</script>
<style>
.....
</style>
```
<img width="1148" alt="스크린샷 2022-09-23 오후 10 54 34" src="https://user-images.githubusercontent.com/15680131/191976693-ad6a44df-ea0c-4ab5-99cb-a2d8827b633d.png">

## 내비게이션 보호
- 다른 경로로 리다이렉션하거나 내비게이션을 취소할 때 사용
- 전역 수준, 라우트 정보 수준, 컴포넌트 수준에서 사용 가능
### 전역 수준
  - 라우팅이 일어나기 전에 실행되는 `beforeEach`와 라우팅이 일어난 후에 실행되는 `afterEach` 메서드가 있다.
  - 각 함수에 to, from, next 파라미터 사용 가능
    - to : 이동하려는 대상 Route 객체
    - from : 이동하기 전의 Route 객체
    - next : 함수형
      - `beforeEach()` 같이 라우팅이 일어나기 전에만 사용 가능
      - next() : 다음 이벤트 훅으로 이동, 이 함수를 호출하지 않으면 다음 이벤트 훅으로 이동하지 않음
      - next(false) : 현재 내비게이션을 중단하고, `from` 라우트 객체의 URI로 재설정
      - next(경로) : 파라미터로 받은 경로로 리다이렉션
      - next(error) : 내비게이션이 중단되고 `router.onError()`를 이용해 등록 된 콜백에 에러 전달
```javascript
const router = new VueRouter({...})

router.beforeEach((to, from, next) => {
  // ...
})
router.afterEach((to, from) => {
  // ...
})
```

### 라우트 정보 수준
- `VueRouter` 객체 안의 라우트 정보에 `beforeEnter` 메서드 작성
```javascript
const router = new VueRouter({
  routes: [
    {
      path: '/contacts/:no',
      component: ContactByNo,
      beforeEnter: (to, from, next) => {

      }
    }
  ]
})
```
- URL 경로에 따른 라우트 정보에 `beforeEnter` 메서드 작성
- `to, from, next`는 `beforeEach`와 동일

### 컴포넌트 수준
- 라이프 사이클 훅과 동일한 방법으로 사용 가능
```vue
const Foo = {
   template: '...',
   beforeRouteEnter (to, from, next) {

   },
   beforeRouteLeave (to, from, next) {

   },
   beforeRouteUpdate(to, from, next) {

   }
}
```
- beforeRouteEnter
  - 렌더링하는 라우트 이전에 호출
  - Vue 인스턴스가 만들어지지 않았기 때문에 this를 이용할 수 없다
- beforeRouteLeave
  - 현재 경로에서 다른 경로로 빠져나갈 때 호출
- beforeRouteUpdate
  - 이미 랜더링된 컴포넌트의 경로가 변경 될 때 호출
  - 현재 컴포넌트의 Vue 인스턴스가 만들어져 있어서 재사용될 때는 `beforeRouteEnter` 훅은 호출되지 않고, `beforeRouteUpdate` 훅이 호출
  - `$route` 옵션에 대한 관찰 속성(watch)을 대신 사용할 수 있음 (중첩 라우트의 `ContactByNo.vue`)
- `beforeRouteEnter`에서 Vue 인스턴스를 사용하고 싶으면 콜백 함수를 이용해 비동기 처리
  - next 함수를 이용해 콜백 함수 전달
```vue
beforeRouteEnter (to, from, next) => {
  next((vm) => {
    // vm이 생성된 vue 인스턴스를 참조
  })
}
```

### 전체 내비게이션 보호 기능의 실행 흐름
- 내비게이션 시작
- 비활성화된 컴포넌트가 있다면 보호 기능 호출
- 전역 수준의 `beforeEach` 훅 호출
- 재사용되는 컴포넌트의 `beforeRouteUpdate` 훅 호출
- 라우트 정보 수준의 `beforeEnter` 훅 호출
- 활성화된 컴포넌트에서 `beforeRouteEnter` 훅 호출
- 내비게이션 완료
- 전역 `afterEach` 훅 호출
- DOM 갱신 트리거됨
- 인스턴스들의 `beforeRouteEnter` 훅에서 `next`에 전달된 콜백 호출(콜백 사용 시에만)

### 내비게이션 보호 기능 예제
- `/contacts`에서 `/contacts/:no`로의 이동만 허용
- ContactByNo.vue
  - `watch : {...}` 코드 삭제하고, `beforeRouteUpdate` 추가
  - `next()`를 반드시 호출해야 한다. 안그러면 내비게이션이 완료되지 않는다.
  - `beforeRouteUpdate` 훅은 라우트 정보가 변경될 때만 호출, 처음 컴포넌트가 생성될 땐 호출되지 않기 때문에 `created` 이벤트 훅도 작성
```vue
.....
<script>
    .....
    created : function() {
        this.no = this.$route.params.no;
    },
    beforeRouteUpdate(to,from,next) {
        console.log("** beforeRouteUpdate")
        this.no = to.params.no;
        next()
    },
    .....
}
</script>
.....
```
<img width="1095" alt="스크린샷 2022-09-24 오전 12 05 09" src="https://user-images.githubusercontent.com/15680131/191992246-1216a490-2a95-451f-a451-ee32fc408f16.png">

- App.vue
  - 전역 수준 보호 기능을 사용하기 위해서 `VueRouter` 객체에 `beforeEach`, `afterEach` 메서드 추가
  - `beforeEach()`에서 반드시 `next()` 호출
  - 라우트 정보 수준 보호 기능을 사용하기 위해서 라우트 정보에 `beforeEnter` 훅 추가, 반드시 `next()` 호출
```vue
.....
<script>
import Home from './components/Home.vue';
import About from './components/About.vue';
import Contacts from './components/Contacts.vue';
import ContactByNo from './components/ContactByNo.vue';
import VueRouter from 'vue-router';

const router = new VueRouter({
  routes : [
    { path:'/',  component: Home },
    { path:'/home', name:'home', component: Home },
    { path:'/about', name:'about',component: About },
    { 
      path:'/contacts', name:'contacts', component: Contacts, 
      children : [
        { 
          path : ':no', name:'contactbyno', component : ContactByNo, 
          beforeEnter : (to,from,next)=> {
            console.log("@@ beforeEnter! : " + from.path + "-->" + to.path)
            next()
          }
        },
      ] 
    }
  ]
})

router.beforeEach((to, from, next) => {
  console.log("** beforeEach!!")
  next();
})
router.afterEach((to, from) => {
   console.log("** afterEach!!")
})


export default {
  name : 'app',
  router
}
</script>
.....
```
<img width="1094" alt="스크린샷 2022-09-24 오전 12 13 39" src="https://user-images.githubusercontent.com/15680131/191994422-9a9a27d0-a974-49f8-94b7-6fb64167b28a.png">

### 내비게이션 제한 예제
- `/contacts/:no`로 이동은 `/contacts/`나 `/contacts/:no` 형태의 URI로부터만 가능하도록 함.
- `beforeEnter` 훅을 이용

- App.vue
  - `beforeEnter` 훅에서 `from`을 이용해 이동 전의 URI를 확인해 `/contacts` 시작하지 않으면 `/home`으로 이동
```vue
.....
<script>
.....
const router = new VueRouter({
  routes : [
    { path:'/',  component: Home },
    { path:'/home', name:'home', component: Home },
    { path:'/about', name:'about',component: About },
    { 
      path:'/contacts', name:'contacts', component: Contacts, 
      children : [
        { 
          path : ':no', name:'contactbyno', component : ContactByNo, 
          beforeEnter : (to,from,next)=> {
            console.log("@@ beforeEnter! : " + from.path + "-->" + to.path)
            if (from.path.startsWith("/contacts"))
              next();
            else
              next("/home");
          }
        },
      ] 
    }
  ]
})
.....
</script>
.....
```
<img width="875" alt="스크린샷 2022-09-24 오전 12 38 07" src="https://user-images.githubusercontent.com/15680131/191999174-2c2dc222-994a-4915-9e6e-bde1938c06ff.png">

- 내비게이션 보호 기능은 사용자 인증 처리하는데에도 사용 가능
  - `beforeEach()`에서 사용자 인증 여부 확인 후 인증하지 않았거나 접근 권한 없으면 로그인 화면으로 이동 시키도록 `next()` 메서드 이용

# 라우팅 모드
- `VueRouter` 객체의 기본 설정은 해시 모드
- URL에서 해시 기호 다음의 경로는 경로가 페이지 내부의 이름으로 여겨저기 때문에 해시 이후 경로가 바뀌더라도 페이지가 다시 로드되지 않음.
- 개발자 도구의 `Network` 탭을 열고 URL을 직접 변경해도 새로운 요청이 일어나지 않음을 확인 가능
- 해시를 제거하려면 `VueRouter` 객체에서 `mode` 옵션을 `history`로 지정

## 라우팅 모드 예제
- App.vue
```vue
.....
<script>
.....
const router = new VueRouter({
  mode : 'history',
  routes : [
    .....
  ]
})
.....
</script>
.....
```
<img width="874" alt="스크린샷 2022-09-24 오전 1 35 40" src="https://user-images.githubusercontent.com/15680131/192009623-4c17897b-3888-47d9-99ec-9e0b01d10f5d.png">
- 직접 URL을 요청할 때 라우트가 존재하지 않아도 오류 발생하지 않음
- 404 오류가 발생할 수 있지만 `index.html` 같이 대체 경로가 존재하면 이 경로로 이동

### 잘못된 경로가 사용되었을 때 오류 예제
- NotFound.vue
```vue
<template>
  <h1>요청하신 경로는 존재하지 않습니다</h1>
</template>
```

- App.vue
```vue
.....
<script>
import Home from './components/Home.vue';
import About from './components/About.vue';
import Contacts from './components/Contacts.vue';
import ContactByNo from './components/ContactByNo.vue';
import NotFound from './components/NotFound.vue';
import VueRouter from 'vue-router';

const router = new VueRouter({
  mode : 'history',
  routes : [
    { path:'/',  component: Home },
    { path:'/home', name:'home', component: Home },
    { path:'/about', name:'about',component: About },
    { 
      path:'/contacts', name:'contacts', component: Contacts, 
      children : [
        { 
          path : ':no', name:'contactbyno', component : ContactByNo, 
          beforeEnter : (to,from,next)=> {
            console.log("@@ beforeEnter! : " + from.path + "-->" + to.path)
            if (from.path.startsWith("/contacts"))
              next();
            else
              next("/home");
          }
        },
      ] 
    },
    { path: '*', component: NotFound }
  ]
})
.....
</script>
.....
```
<img width="865" alt="스크린샷 2022-09-24 오전 1 41 55" src="https://user-images.githubusercontent.com/15680131/192010642-3c66e59f-d63d-4c41-84c6-a5e7c518d314.png">

- 서버를 사용하는 경우 서버 쪽 라우트를 이용해서도 처리 가능

# 라우트 정보를 속성으로 연결하기
- 컴포넌트를 라우트 객체에 의존하여 사용하는 것은 재사용에 좋지 않음
- `this.$route`에 의존적이기 때문에 라우팅을 사용하지 않는 경우 사용 불가
- `params` 정보를 속성에 연결 가능
  - 컴포넌트에서 속성을 정의하고 `this.$route.params` 정보를 할당

## 라우트 정보를 속성으로 연결하기 예제
- App.vue
  - route 설정 정보에 `props:true` 추가
    - `route.params` 정보를 동일한 `props`에 할당
    - 이 예제에선 `:no`를 `ContactByNo.vue` 컴포넌트의 `no` 이름의 `props`dㅔ 전달
```vue
.....
<script>
.....
const router = new VueRouter({
  mode : 'history',
  routes : [
    { path:'/',  component: Home },
    { path:'/home', name:'home', component: Home },
    { path:'/about', name:'about',component: About },
    { 
      path:'/contacts', name:'contacts', component: Contacts, 
      children : [
        { path : ':no', name:'contactbyno', component : ContactByNo, props:true }
      ] 
    },
    { path: '*', component: NotFound }
  ]
})
.....
</script>
.....
```

- ContactByNo.vue
  - `porps` 옵션 추가, `no` 데이터 추가
  - `created, beforeRouteUpdate` 삭제
  - `data` 옵션의 `no` 삭제
```vue
.....
<script>
import contactlist from '../ContactList';

export default {
    name : 'contactbyno',
    props : ['no'],
    data : function() {
        return {
            contacts : contactlist.contacts
        }
    },
    // created 이벤트 훅이 더이상 필요하지 않기 때문에 삭제
    // beforeRouteUpdate 내비게이션 보호 기능도 삭제
    .....
}
</script>
.....
```
<img width="875" alt="스크린샷 2022-09-24 오전 1 55 54" src="https://user-images.githubusercontent.com/15680131/192013013-3067f6bf-3189-4d18-894a-e9980dfa3884.png">

- params 정보가 아닌 query 정보 등이 속성에 부여되어야 하는 경우
  - ex) `/contactbyno?no=1004`
  - `routes` 정보에 `props` 속성으로 함수를 할당
  - 함수의 리턴값이 속성으로 부여
```vue
//no 속성, path 속성에 라우트 정보를 부여함.
function connectQueryToProp(route) {
  return { no : route.query.no, path : route.path };
}

const router = new VueRouter({
  routes: [
    .....
    { path: '/contactbyno', component: ContactByNo, props: connectQueryToProp }
  ]
})
```