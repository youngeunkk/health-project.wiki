URL 경로에 따라 적절한 컴포넌트를 렌더링 하기 위해 react Router을 사용했습니다.

**index.js**
```
import { BrowserRouter } from 'react-router-dom';

...생략...

<React.StrictMode>
  <BrowserRouter>
    <App />
  </BrowserRouter>
</React.StrictMode>
```


**App.js**
```
import { Routes, Route, useNavigate} from 'react-router-dom';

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
      </Routes>
    </div>
 )

}
```


**Card.js**
```
import { useDispatch, useSelector } from "react-redux";
import { useNavigate } from "react-router-dom";
import { deleteRecode } from '../Slice/recodeSlice';


function Card() {

    const recode = useSelector(state => state.recode);
    const dispatch = useDispatch();
    const navigate = useNavigate();

    return (
        <div className="read">
            {
                recode.map(card => (
                    
                    <div className="card" key={card.id}>
                        <h4>{card.date}</h4>
                        <p>{card.body}</p>
                        <div className="deleteArea">
                            <button id="delete" onClick={()=>{ dispatch(deleteRecode(card.id)) }}>삭제</button>
                            <button id="update" onClick={()=>{navigate(`/update/${card.id}`)}}>수정</button>
                              {/* id값과 일치하는 recode(훈련일지)를 불러옴 */}
                        </div>
                    </div>
            
                )
                )
            }
        </div>
    )
}
export default Card;

```

위 Card.js 에서   

**<button id="update" onClick={()=>{navigate(`/update/${card.id}`)}}>수정</button>**   

-> id 값과 일치하는 recode(훈련일지)를 불러옴 

