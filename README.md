# I have implemented a car rental layout
Here you can see the implementation of the layout **[DIZRENTAL](https://www.figma.com/design/Xz2zuX7Uus6inkUqLVdLyI/Landing-page---%D0%90%D1%80%D0%B5%D0%BD%D0%B4%D0%B0-%D0%B0%D0%B2%D1%82%D0%BE-(Copy)?node-id=8021-1173&t=b9N5GIg5bCxTCtAh-0 )**

## Languages ​​in which the layout was implemented

### 1. **css**
code example:
```css
.preloader {
    position: fixed;
    inset: 0;
    z-index: 1001;
    background: #f4f4f4;
}
```
### 2. **html**
code example:
```html
<div class="preloader">
        <div class="preloader__row">
            <h1 class="preloader__title title">Загрузка</h1>
            <div class="preloader__road"></div>
            <div class="preloader__city"></div>
            <div class="preloader__car">
                <img src="img/preloader/car.png" alt="машина прелоадер">
                <div class="preloader__wheels">
                    <img class="preloader__wheel" src="img/preloader/wheel.png" alt="колесо">
                    <img class="preloader__wheel" src="img/preloader/wheel.png" alt="колесо">
                </div>
            </div>
        </div>
    </div>
```
### 3. **js**
code example:
```js
if (window.innerWidth >= 1000) {

        window.onload = function () {
            window.setTimeout(function () {
                document.body.classList.add('loaded_hiding')
                window.setTimeout(function () {
                    document.body.classList.remove('preloader--opened')
                    document.body.classList.add('loaded')
                    document.body.classList.remove('loaded_hiding')
                }, 500)
            }, 2000)
        }
    } else {
        document.body.classList.remove('preloader--opened')
        document.body.classList.add('loaded')
    }
```
## This repository was created to demonstrate my skills
I will be glad to see your ratings

npm create vite@latest people-app -- --template react

import { useState, useEffect } from 'react';
import './App.css';


function App() {
  const [users, setUsers] = useState([]);


  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(false);


  const [search, setSearch] = useState('');
  const [gender, setGender] = useState('all');
  const [country, setCountry] = useState('all');


  const [page, setPage] = useState(1);
  const [selectedUser, setSelectedUser] = useState(null);


  useEffect(() => {
    fetch('https://randomuser.me/api/?results=48')
      .then((response) => {
        if (!response.ok) {
          throw new Error();
        }


        return response.json();
      })
      .then((data) => {
        setUsers(data.results);
        setLoading(false);
      })
      .catch(() => {
        setError(true);
        setLoading(false);
      });
  }, []);


  const filteredUsers = users.filter((user) => {
    const fullName = user.name.first + ' ' + user.name.last;


    const matchesSearch =
      fullName.toLowerCase().includes(search.toLowerCase()) ||
      user.email.toLowerCase().includes(search.toLowerCase());


    const matchesGender = gender === 'all' || user.gender === gender;


    const matchesCountry =
      country === 'all' || user.location.country === country;


    return matchesSearch && matchesGender && matchesCountry;
  });


  const usersPerPage = 12;


  const totalPages = Math.ceil(filteredUsers.length / usersPerPage);


  const currentUsers = filteredUsers.slice(
    (page - 1) * usersPerPage,
    page * usersPerPage,
  );


  const countries = [...new Set(users.map((user) => user.location.country))];


  if (loading) {
    return <h2>Загрузка пользователей...</h2>;
  }


  if (error) {
    return <h2>Ошибка загрузки пользователей</h2>;
  }


  return (
    <>
      <h1>Пользователи</h1>


      <input
        type="text"
        placeholder="Поиск по имени или email"
        value={search}
        onChange={(e) => {
          setSearch(e.target.value);
          setPage(1);
        }}
      />


      <select
        value={gender}
        onChange={(e) => {
          setGender(e.target.value);
          setPage(1);
        }}
      >
        <option value="all">Любой пол</option>
        <option value="male">Мужчины</option>
        <option value="female">Женщины</option>
      </select>


      <select
        value={country}
        onChange={(e) => {
          setCountry(e.target.value);
          setPage(1);
        }}
      >
        <option value="all">Любая страна</option>


        {countries.map((item) => (
          <option key={item} value={item}>
            {item}
          </option>
        ))}
      </select>


      <button
        onClick={() => {
          setSearch('');
          setGender('all');
          setCountry('all');
          setPage(1);
        }}
      >
        Сбросить
      </button>


      <h2>Всего пользователей: {filteredUsers.length}</h2>


      <div className="users">
        {currentUsers.map((user) => (
          <div
            className="user-card"
            key={user.login.uuid}
            onClick={() => setSelectedUser(user)}
          >
            <img src={user.picture.large} alt="Фото пользователя" />


            <h3>
              {user.name.first} {user.name.last}
            </h3>


            <p>Возраст: {user.dob.age}</p>
            <p>Email: {user.email}</p>
            <p>Страна: {user.location.country}</p>
          </div>
        ))}
      </div>


      {filteredUsers.length === 0 && <p>Пользователи не найдены</p>}


      <div className="pagination">
        <button disabled={page === 1} onClick={() => setPage(page - 1)}>
          Назад
        </button>


        <span>
          {page} / {totalPages || 1}
        </span>


        <button
          disabled={page === totalPages || totalPages === 0}
          onClick={() => setPage(page + 1)}
        >
          Далее
        </button>
      </div>


      {selectedUser && (
        <div className="modal">
          <div className="modal-content">
            <button onClick={() =>
            setSelectedUser(null)}>Закрыть</button>


            <img src={selectedUser.picture.large} alt="Фото пользователя" />


            <h2>
              {selectedUser.name.first} {selectedUser.name.last}
            </h2>


            <p>Пол: {selectedUser.gender}</p>
            <p>Возраст: {selectedUser.dob.age}</p>
            <p>Email: {selectedUser.email}</p>
            <p>Телефон: {selectedUser.phone}</p>
            <p>Страна: {selectedUser.location.country}</p>
            <p>Город: {selectedUser.location.city}</p>
            <p>
              Адрес: {selectedUser.location.street.name},{' '}
              {selectedUser.location.street.number}
            </p>
          </div>
        </div>
      )}
    </>
  );
}


export default App;




.modal {
  position: fixed;
  inset: 0;
  background: #0008;
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  padding: 25px;
  border-radius: 10px;
  width: 400px;
  max-width: 90%;
}

.modal-content img {
  width: 120px;
  border-radius: 10px;
}
