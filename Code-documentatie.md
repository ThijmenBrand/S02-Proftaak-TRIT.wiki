# Vuejs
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