# emotion 사용 컨벤션

React 함수 컴포넌트 파일 내부에 style 로직이 들어가지 않도록 작성한다. 방법은 아래와 같다.

```js
// src/components/TodoList.styled.ts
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
