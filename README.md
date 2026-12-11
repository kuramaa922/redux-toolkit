# Начало работы с Redux Toolkit

Так как Redux существует отдельно от React, для работы с ним нужно установить через пакетный менеджер (npm/yarn) три пакета:

npm i react-redux — биндинги для React

npm i @types/react-redux — типы для React-Redux

npm i @reduxjs/toolkit — это библиотека, предоставляющая набор инструментов для упрощения и ускорения процесса разработки приложений на React с использованием Redux, разработанная командой Redux. Далее будет использоваться сокращение RTK (React Toolkit).

Возможно ты заметил, что мы не установили пакет Redux. На данный момент многие методы из Redux являются deprecated, то есть устаревшими, в том числе createStore (создание store), и команда Redux рекомендует использовать RTK вместо Redux.

## React-Redux Provider
Redux и React — это разные библиотеки, поэтому для их совместной работы необходимо использовать библиотеку React-Redux. Она предоставляет компонент Provider, который работает с контекстом в React. Чтобы их связать, нужно обернуть React-приложение в компонент Provider (он позволяет всему приложению узнать о существовании Redux store) и передать в него Redux store.

src/main.tsx
```javascript
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import store from './store';
import App from './App';

ReactDOM.render(
  <React.StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </React.StrictMode>,
  document.getElementById('root')
);
```
Теперь в любом компоненте React (и во всём документе) нам доступны хуки useSelector, чтобы получать данные из store и подписываться на них, и useDispatch, чтобы диспатчить события (actions) и модифицировать store.

## Конфигурация store
Все, что связано со store, будем хранить в папке src/store. Создадим в ней файл store.ts:

```javascript
import {combineReducers, configureStore} from "@reduxjs/toolkit";
import todoReducer from './reducers/TodoSlice'

// создаем корневой редьюсер с помощью функции combineReducers
// в нашем примере только один редьюсер, но в большом приложении их будет много
const rootReducer = combineReducers({
    todoReducer,
})

export const setupStore = () => {
    return configureStore({ // тут конфигурируем Redux-хранилище
        reducer: rootReducer, // сам редьюсер создадим дальше
    })
}

// создадим типы состояния, store и тип диспатча, которые понадобятся нам дальше
export type RootState = ReturnType<typeof rootReducer> 
export type AppStore = ReturnType<typeof setupStore>
export type AppDispatch = AppStore['dispatch']
```

Далее создадим кастомные хуки для работы с Redux, чтобы нам было удобно работать с типами. Для этого создадим папку src/hooks и файл redux.ts.

src/hooks/redux.ts:
```javascript
import {TypedUseSelectorHook, useDispatch, useSelector} from "react-redux";
import {AppDispatch, RootState} from "../store/store";

export const useTypedDispatch = () => useDispatch<AppDispatch>();
export const useTypedSelector: TypedUseSelectorHook<RootState> = useSelector;
```

В примере выше мы создаем кастомный селектор, который знает о типе стейта, это нужно, чтобы в компоненте, где мы будем использовать селектор, можно было комфортно работать с типами.

## Слайсы

Слайс — это объект, который содержит редьюсеры в RTK и автоматически генерирует экшены и типы экшенов и возвращает редьюсер. Функция createSlice принимает объект со следующими полями:
- name — имя слайса
- initialState — начальное состояние
- reducers — объект с редьюсерами 

В папке src/reducers создаем файл TodoSlice.ts:
```javascript
import { Todo } from "../../types/Todo";
import { createSlice, PayloadAction } from "@reduxjs/toolkit";
import { v4 as uuidv4 } from 'uuid';

interface TodoState {
    todoList: Todo[];
}

const initialState: TodoState = {
    // так как мы в этом уроке не реализуем форму добавления ToDo, то просто для примера добавим несколько ToDo в initialState,
   // если бы мы реализовывали полноценное приложение, то в initialState.todoList был бы пустой массив
    todoList: [
        {
              id: uuidv4(),
              text: ‘Сходить в магазин’,
              completed: true,
          },
        {
              id: uuidv4(),
              text: ‘Пройти лекцию по React’,
              completed: false,
          }
    ], 
}

export const todoSlice = createSlice({
    name: todoList,
    initialState,
    reducers: {
       // реализуем для примера 2 редьюсера — toggle “Сделано” и удаление ToDo
        toggleComplete(state, action) {
            const toggledTodo = state.todos.find(todo => todo.id === action.payload.id);
            toggledTodo.completed = !toggledTodo.completed;
        },
        removeTodo(state, action) {
            state.todos = state.todos.filter(todo => todo.id !== action.payload.id);
        }
   },
})

// сгенерированные экшены
export const {addTodo, toggleComplete, removeTodo} = todoSlice.actions;

// редьюсер
export default todoSlice.reducer;
```

Теперь нам нужно убедиться, что созданный store импортирован в файл src/main.tsx и передан в Provider.

## Пример использования в компонентах

У нас есть следующие файлы:
src/components/TodoList.tsx:
```javascript
import TodoItem from './TodoItem';

export const TodoList = () => {
  return (
    <ul>
      {todos.map((todo) => (
        <TodoItem
          key={todo.id}
          {...todo}
        />
      ))}
    </ul>
  );
};
```

src/components/TodoItem.tsx:
```javascript
export const TodoItem = ({ id, text, completed }) => {
  return (
    <li>
      <input
        type='checkbox'
        checked={completed}
        onChange={() => {}}
      />
      <span>{text}</span>
      <button onClick={() => {}}>Удалить</button>
    </li>
  );
};
```

Первым шагом нам нужно достать данные из store и отобразить их в src/components/TodoList.tsx. Как раз тут нам и понадобится селектор и кастомный хук useTypedSelector:
```javascript
import { useTypedSelector } from '../hooks/redux';
import TodoItem from './TodoItem';

export const TodoList = () => {
  const todoList = useTypedSelector(state => state.todos.todoList);
  return (
    <ul>
      {todoList.map((todo) => (
        <TodoItem
          key={todo.id}
          {...todo}
        />
      ))}
    </ul>
  );
};
```

Далее добавим обработку нажатия на checkbox “Сделано” и удаление ToDo элемента:

src/components/TodoItem.tsx:
```javascript
import { toggleComplete, removeTodo } from '../store/todoSlice'; // импорт экшенов из слайса
import { useTypedDispatch } from '../hooks/redux';

export const TodoItem = ({ id, text, completed }) => {
  const dispatch = useTypedDispatch();

  return (
    <li>
      <input
        type='checkbox'
        checked={completed}
        {* добавляем диспатч экшена toggleComplete и передаем id *}
        onChange={() => dispatch(toggleComplete({ id })}
      />
      <span>{text}</span>
     {* добавляем диспатч экшена removeTodo и передаем id *}
      <button onClick={() => dispatch(removeTodo({ id }))}>Удалить</button>
    </li>
  );
};
```

Теперь можно удалять ToDo элемент и тогглить “Сделано” в списке ToDo с помощью RTK.

## Redux Devtools

У Redux есть удобные инструменты разработки для браузера. Чтобы их установить, нужно найти в магазине расширение Redux DevTools и установить его
<img width="846" height="360" alt="image" src="https://github.com/user-attachments/assets/0a5cf5bd-63e8-4290-a82e-0da667abe9f5" />

Далее необходимо перезагрузить страницу, открыть стандартные инструменты разработки и перейти во вкладку Redux

<img width="1290" height="508" alt="image" src="https://github.com/user-attachments/assets/c38bf067-5277-42be-bb74-ebebf6c71553" />

Тут можно посмотреть текущий State, State в предыдущие моменты времени, Actions, Diff — как изменился State, и так далее

## Дополнительно
- https://redux.js.org/toolkit/introduction/getting-started
