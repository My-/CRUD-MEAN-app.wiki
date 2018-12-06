Welcome to the CRUD MEAN Recipe App wiki!

# NOTE: keys.js file is needed to make it work!! 
## But for obvious reasons, it's not commited.
## During developmet app grown way to big and to complex (over 120 commits during 3 weeks), and without apropriate tests it was very hard to debug. It's why here some parts are not 100% finished (backend ~98% done and frontend ~60% done).

### Mango DB can store: 
- users (in use)
- recipes (in use)
- comments (in use)
- alergies (not in use)
- ingredients (not in use)

### EXPRESS routes (used Promices only(no callback hell)):
- user (full CRUD, 7 end point, `user-routs.js` + 1 login end point inside `auth-routs.js)
- recipes (full CRUD, 6 end ponts, `recipe-routs.js` )
- comments (no update CR_D, 3 end points, `comments-routs.js`

### Angular 7:
- All used Materials are inside `material.modules.ts` (~20).
- All components are inside `components` folder (~15).
- All services are inside `services` folder (~5).
- All models are in `model` folder (~5)

With the angular app you can:
- create new user,
- create new recipe ( as logged user and as anonymous),
- create a comment on any recipe (must be logged in)
- read user (login)
- read recipes (all & users)
- read comments (appears under recipe)
- Update comment (must be logged in)
- delete recipes ( must be logged in)



## Some screenshots
[pic 1](https://galwaymayoinstitute-my.sharepoint.com/:i:/r/personal/g00339629_gmit_ie/Documents/meanApp/Screenshot%20from%202018-12-03%2001-19-05.png?csf=1&e=fvpMFM)
[pic 2](https://galwaymayoinstitute-my.sharepoint.com/:i:/r/personal/g00339629_gmit_ie/Documents/meanApp/Screenshot%20from%202018-12-03%2001-21-07.png?csf=1&e=hX4LxY)
![pic 3](https://galwaymayoinstitute-my.sharepoint.com/:i:/r/personal/g00339629_gmit_ie/Documents/meanApp/Screenshot%20from%202018-12-03%2001-23-00.png?csf=1&e=fX3TT5)


