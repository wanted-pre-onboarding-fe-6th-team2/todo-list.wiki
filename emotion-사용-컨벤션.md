# emotion 사용 컨벤션

React 함수 컴포넌트 파일 내부에 style 로직이 들어가지 않도록 작성한다.
방법은 하나의 컴포넌트를 만들때 컴포넌트명으로 폴더를 하나 만든 후, 하위에 컴포넌트 파일과 스타일 파일을 각각 작성하여 아래와 같이 사용해준다.

```js
// src/components/TodoList.styled.js
import styled from '@emotion/styled';

export const TodoList = styled.ul`
  width: 700px;
`;

export const TodoItem = styled.li`
  width: 100%;
`;

```

```jsx
// src/components/TodoList/TodoList.js
import * as Styled from './TodoList.styled';

const TodoList = () => (
  <div>
    <Styled.TodoList>
      <Styled.TodoItem />
    </Styled.TodoList>
  </div>
);

export default TodoList;
```
