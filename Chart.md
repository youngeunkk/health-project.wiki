날짜 별로 중량 값들을 Chart로 사용하기 위해 **recharts** 라이브러리 이용했습니다.   


**Home.js**
```
import { useSelector } from 'react-redux';
import { LineChart, Line, CartesianGrid, XAxis, YAxis, Tooltip } from 'recharts';


function Home(props){

  const CustomTooltip = ({ active, payload, label }) => {
    if (active && payload && payload.length) {
      return (
        <div className="custom-tooltip">
          <p>{`${payload[0].value}`}</p>
        </div>
      );
    }
    return null;
  };

  const squatData = useSelector(state => {
    return state.squatData;
  });
  const benchData = useSelector(state => {
    return state.benchData;
  });
  const deadliftData = useSelector(state => {
    return state.deadliftData;
  });

  const squatChart = (
    <LineChart width={480} height={360} data={squatData}>
      <Line type="monotone" dataKey="uv" stroke="#8884d8" />
      <CartesianGrid stroke="#ccc" />
      <XAxis dataKey="date" />
      <YAxis />
      <Tooltip content={<CustomTooltip/>}/>
    </LineChart>
  );

  const benchpressChart = (
    <LineChart width={480} height={360} data={benchData}>
      <Line type="monotone" dataKey="uv" stroke="#8884d8" />
      <CartesianGrid stroke="#ccc" />
      <XAxis dataKey="date" />
      <YAxis />
      <Tooltip content={<CustomTooltip/>}/>
    </LineChart>
  );

  const deadliftChart = (
    <LineChart width={480} height={360} data={deadliftData}>
      <Line type="monotone" dataKey="uv" stroke="#8884d8" />
      <CartesianGrid stroke="#ccc" />
      <XAxis dataKey="date" />
      <YAxis />
      <Tooltip content={<CustomTooltip/>}/>
    </LineChart>
  );


  return (

    <div className="home">
    ... 생략...
      <div className="chart">
        <ul>
          <li>{squatChart}<h4>squat</h4></li>
          <li>{benchpressChart}<h4>benchpress</h4></li>
          <li>{deadliftChart}<h4>deadlift</h4></li>
        </ul>
      </div>
     ...생략
    </div> 
 
 )
}
```   

1. <LineChart>의 data에 들어갈 값으로 useSelector로 찾아온 각 squatData, benchData, deadliftData를 넣어줍니다.   
(각 data에는 날짜와 중량을 객체로 담고있는 배열형식의 데이터가 존재합니다.)  
  * dateKey 값은 uv로 중량을 나타냅니다.   
  * <XAis dataKey="date"/>은 날짜를 나타냅니다.   
   
2. chart에 마우스로 포인터를 주었을 때 값을 표현하고 싶었습니다.   
   그래서 <Tooltip />에 content값을 주었습니다.   
```
const CustomTooltip = ({ active, payload, label }) => {
    if (active && payload && payload.length) {
      return (
        <div className="custom-tooltip">
          <p>{`${payload[0].value}`}</p>
        </div>
      );
    }
    return null;
  };
```
* active : 현재 마우스가 차트 내부에 위치하여 튤립이 활성화되었는지 여부를 나타냅니다.   
* payload : 현재 마우스 위치에 놓여져있는 데이터를 나타냅니다.   
* label : x축 또는 y축 라벨 값을 나타냅니다.

-> active가 true이고 payload가 존재하는 경우에만 Tooltip을 렌더링합니다. 이를 통해 차트의 데이터 포인트에만   
   튤립이 표시되도록 구현하였습니다. 