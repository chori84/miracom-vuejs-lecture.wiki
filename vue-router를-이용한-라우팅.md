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
  - `<router-view></router-view> 컴포넌트를 사용하여 `ContactByNo.vue` 컴포넌트를 렌더링할 수 있도록 함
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
  watch : {
    '$route'(to, from) {
        this.no = to.params.no;
    }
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

<img width="1153" alt="스크린샷 2022-09-22 오후 10 09 04" src="https://user-images.githubusercontent.com/15680131/191755609-602952ea-1a58-4542-83c2-81186e6e36e7.png">
