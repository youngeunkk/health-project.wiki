URL 경로에 따라 적절한 컴포넌트를 렌더링 하기 위해 react Router을 사용했습니다.


```
import { BrowserRouter } from 'react-router-dom';

...생략...

<React.StrictMode>
  <BrowserRouter>
    <App />
  </BrowserRouter>
</React.StrictMode>
```
index.js


```
import { Routes, Route, useNavigate} from 'react-router-dom';

...생략...

function App() {

...생략...

 return (
   <div className="App">
      <Routes>
        <Route path="/" element={
          <Home onChangeNewPRMode={onChangeNewPRMode} 
                  onChangeRecodeMode={onChangeRecodeMode}
                  onChangeWeightMode={onChangeWeightMode}
                />}/>
        <Route path="/weight" element={<Weight/>}/>
        <Route path="/NewPR" element={<NewPR onCreatePR={onCreatePR}/>}/>
        <Route path="/recode" element={<Recode onChangeHomeMode={onChangeHomeMode}/>}/>
        <Route path="/update/:id" element={<Update onChangeHomeMode={onChangeHomeMode}/>}/>
        <Route path="/login" element={<Login/>}/>
        <Route path="/sineup" element={<SineUp/>}/>
      </Routes>
    </div>
 )

}
```
App.js



