새로고침을 해도 데이터를 유지하기 위해서 redux-persist를 사용했습니다.

**store.js**
```
import { combineReducers, configureStore } from "@reduxjs/toolkit";
import persistReducer from "redux-persist/es/persistReducer";
import storage from "redux-persist/lib/storage";
import benchSlice from "./Slice/benchSlice";
import deadliftSlice from "./Slice/deadliftSlice";
import recodeSlice from "./Slice/recodeSlice";
import squatSlice from "./Slice/squatSlice";


const persistConfig = {
    key: 'root',
    storage,
};


const reducers = combineReducers({
    squatData: squatSlice.reducer,
    benchData: benchSlice.reducer,
    deadliftData: deadliftSlice.reducer,
    recode: recodeSlice.reducer
})

const persistedReducer = persistReducer(persistConfig, reducers);


const store = configureStore({
    reducer: persistedReducer,
    middleware: (defaultMiddleware) =>
        defaultMiddleware({
            serializableCheck: false
        })
});

export default store;
```

1. **persistConfig**로 모듈을 불러오고 config 설정   

2. **combineReducers**로 여러개의 reducer를 하나의 root reducer로 합쳐줌   

3. **persistReducer(config, reducers)**로 인자로 받은 config 객체를 reducer 함수에 적용하여 enhanced reducer를 반환함   

4. serializableCheck를 사용하지 않도록 middleware 설정   
   
   

---
   

**index.js**
```
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';
import reportWebVitals from './reportWebVitals';
import store from './store';
import { Provider } from 'react-redux';
import { BrowserRouter } from 'react-router-dom';
import { PersistGate } from 'redux-persist/integration/react';
import persistStore  from 'redux-persist/es/persistStore';

export let persistor = persistStore(store);

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <BrowserRouter>
      <Provider store={store}>
        <PersistGate loading={null} persistor={persistor}>
          <App />
        </PersistGate>
      </Provider>
    </BrowserRouter>
  </React.StrictMode>
);

```

1. **PersistGate**와 **persistStore** import를 해옴.
2. **persistStore(store)**
* 유지하고 싶은 redux store를 인자로 넣으면 persistor 객체 반환   
3. **PersistGate**
* 유지되는 store 값이 다시 redix에 저장될 때까지 app의 UI 렌더링을 지연시킴
  * loading: 로딩 과정에서 보여줄 컴포넌트
  * persistor: 로컬스토리지에 저장할 store (persistStore이 반환한 persistor 객체를 전달하면 됨)




