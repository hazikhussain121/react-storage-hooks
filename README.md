# react-storage-hooks

Simple React hooks for localStorage and sessionStorage.

## Install

```bash
npm install react-storage-hooks
```

## Usage

```jsx
import { useLocalStorage, useSessionStorage } from 'react-storage-hooks';

function App() {
  const [name, setName] = useLocalStorage('name', '');
  
  return (
    <input 
      value={name} 
      onChange={(e) => setName(e.target.value)} 
    />
  );
}
```

## Hooks

- `useLocalStorage(key, initialValue)` - persists to localStorage
- `useSessionStorage(key, initialValue)` - persists to sessionStorage  
- `useLocalStorageWithSync(key, initialValue)` - syncs across browser tabs

## License

MIT
