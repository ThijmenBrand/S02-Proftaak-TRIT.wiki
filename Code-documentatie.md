# Algemeen
* within the whole application we make use of the vue [composition api](https://vuejs.org/guide/extras/composition-api-faq.html#what-is-composition-api). this means everyting goes inside of the `setup(){}` function. so do not use the vue options api


* In the global store `store/index.ts` there is a variable called is loading. this is used to show an loading icon when the api response is loading. To make use of this set it to true just before you make the api call and when it has responded with status code >=200 && <=299 you set it back to false. then in you component you get the state with a getter and computed function and with a v-if you check if it is true or false

_this is in you store file under actions_
`getAllTribes: async (context: any) => {
      context.rootState.loading = true;
      const { data, status } = await tribeService.getAllTribes();
      if (status >= 200 && status <= 299) {
        context.rootState.loading = false;
        context.commit("SET_TRIBE_LIST", data);
      }
    },`

then in your component
first you import the loading component from `import {Loader} from "@/components/loader/loader.vue"`
then you register it in the components section: `components: {Loader, ...otherComponents},`
and then you can use it inside the template section.
`<Loader v-if="loading" />
<div v-else>content</div>`

then you have to import the store (asuming you know how this works) and create a computed property with the getter to the loader.
`setup() {
const store = useStore();
const loading = computed(():boolean => store.getters["isLoading"]);
return {loading}
}`

# computed property
the computed property is part of the reactive api. it watches the data that is inside it want when it changes it syncs with the screen.
[computed property](https://vuejs.org/guide/essentials/computed.html#basic-example)

# Vuex
We use vuejs with vuex as state management. Vuex is used to store the state of different components and pages within the application. The store will be made out of different modules. A module is a part of the store based on the data it holds. e.g. we have a store called tribes that holds all the information and functions that are a part of the functionality 'tribe'. A store is made up of four different parts
`state: {
  exampleArray: [],
},
getters: {
  getExampleArray: (state: any) => {return state.exampleArray},
},
actions: {
  getDataFromBackend: async (context: any, input: any) => {
    const data = await functionToGetData;
    context.commit("setExampleArray", data);
  }
},
mutations: {
  setExampleArray(state: any, data: any[]) {state.exampleArray = data},
}`

the state is data. it holds variables.
the getters are funtions that give back the state. So NEVER access the state directly
the actions handle complex tasks such as calling the backend, after is got his data you can do things with it.
mutations mutate the state. so data that came from an action can be saved in the state. NEVER alter the state from anywhere else.

you can use this the store from within components. to do this `import {useStore} from "vuex"` then in your setup you make an instance of the store by `const store = useStore();` and then you can use it.

the store has a few methods: commit, dispatch, getters.
this accesses the getters: `store.getters["getExampleArray"];`
this accesses the actions: `store.dispatch("getDataFromBackend", data);`
this accesses the mutations: `store.commit("setExampleArray", data);`

A module is namespaced, this means you can specify the path in the task you want to perform. this is as follows `store.getters["tribes/getExampleArray"];`