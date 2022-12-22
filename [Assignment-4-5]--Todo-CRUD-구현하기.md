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
