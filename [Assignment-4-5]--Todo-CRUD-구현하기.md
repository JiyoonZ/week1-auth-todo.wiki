# Assignment4
> /todo경로에 접속하면 투두 리스트의 목록을 볼 수 있도록 해주세요
- 리스트 페이지에는 투두 리스트의 내용과 완료 여부가 표시되어야 합니다.
- 리스트 페이지에는 입력창과 추가 버튼이 있고, 추가 버튼을 누르면 입력창의 내용이 새로운 투두 리스트로 추가되도록 해주세요

## 1. 투두 리스트 읽어오기 
📄 src>pages>Todo.js
- `refresh` 함수
  - api 호출하는 비동기 함수를 따로 선언한뒤 상태관리중인 todo에 set해주기
  - 초기 렌더링시 api 함수 호출
```js
  const [todos, setTodos] = useState([]);
  useEffect(() => {
    refresh();
  }, []);
  const refresh = async () => {
    const resp = await getTodos();
    setTodos(resp.data);
  };

``` 
🏁 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/15eba601520724c22b0bf552e74097e55e47498f

## 2. 투두리스트 추가하기
📄 src>components>TodoForm.js
- `submitHandler` 함수
  - todo를 추가하는 post api 호출 
  - input태그 초기화 및 todo 상태값 초기와 
  - 추가하는 버튼 클릭후 바로 반영된 리스트를 렌더링하기 위해서 위에서 설명한 refresh 함수를 Todo(부모컴포넌트)로 부터 받아와 호출
```js
const sumbitHandler = async (evt) => {
    evt.preventDefault();
    if (newTodo) {
      await postTodo(newTodo);
      inputRef.current.value = '';
      inputRef.current.focus();
      setNewTodo('');
      refresh();
    }
  };
```

🏁 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/6ad32f9eb01c62d1eff1bc0f788b80a508ad5961

# Assignment5
> 투두 리스트의 수정, 삭제 기능을 구현해주세요
- 투두 리스트의 개별 아이템 우측에 수정버튼이 존재하고 해당 버튼을 누르면 수정모드가 활성화되고 투두 리스트의 내용을 수정할 수 있도록 해주세요
- 수정모드에서는 개별 아이템의 우측에 제출버튼과 취소버튼이 표시되며 해당 버튼을 통해서 수정 내용을 제출하거나 수정을 취소할 수 있도록 해주세요
- 투두 리스트의 개별 아이템 우측에 삭제버튼이 존재하고 해당 버튼을 누르면 투두 리스트가 삭제되도록 해주세요


## 1. 투두리스트 수정하기

### input 태그 활성화와 버튼 변경하기 
📄 src>components>todo>TodoItem.js
- `editHandler` 함수 : 수정트리거 버튼, 수정취소 버튼의 클릭이벤트 등록
- isEdit 변수로 투두아이템의 현재상태 관리(수정중인지 아닌지)
- editTodo 변수로 변경된 내용의 투두아이템의 value 값을 관리 

```js
  const editHandler = () => {
    setIsEdit((prev) => !prev);  // 이값에 따라 input 태그 or div 태그
    setEditTodo(todo.todo);   // 수정이 완료된 상태가 아니기때문에 기존의 값으로 set
  
  };

```
### 투두 아이템의 완료상태와 value 값 변경하기
📄 src>components>todo>TodoItem.js
- `completeHandler` : 체크 박스 onChange 에 등록
```js
const [isChecked, setIsChecked] = useState(todo.isCompleted); // 기존 값을 초기값으로 
 const completeHandler = async () => {
    setIsChecked((prev) => !prev);
  };
```
- isChecked 값이 변경될때마다 수정하는 api 호출
```js

useEffect(() => {
    updateApi();
  }, [isChecked]);
```

-`changeHandler` : input태그 활성화후 값이 변경될때마다 변경된 값 반영하기
```js
  const changeHandler = (evt) => {
    const {
      target: { value },
    } = evt;
    setEditTodo(value);
  };
```

### 수정완료하여 반영하기

📄 src>components>TodoItem.js
- `updateApi` 함수
```js
  const updateApi = async () => {
    await updateTodo(todo.id, editTodo, isChecked);  //기존 Id값, 수정된 내용, 완료여부
  };
```

📄 src>components>TodoItem.js
- `submitEditTodo` 함수 : 수정확인 버튼에 등록
```js
  const submitEdidTodo = () => {
    setIsEdit((prev) => !prev);
    if (window.confirm("정말 수정하시겠습니까?")) {
      updateApi();
    }
  };
```


🏁 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/3929682de7ce1bb6d558b1bee775db24dfbffddd

## 2. 투두리스트 삭제하기 
📄 src>components>TodoItem.js
- `delHandler` 함수 : 삭제버튼에 등록
```js
  const delHandler = async (id) => {
    const isDel = window.confirm('정말 삭제하시겠습니까?');
    if (isDel) {
      await deleteTodo(id);
      refresh();
    }
  };
```
🏁 commit : https://github.com/JiyoonZ/week1-auth-todo/commit/16dcead750ad363ea13669fd08a6e0e5c4f4f59c