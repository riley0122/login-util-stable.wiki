## login options
normal:
```python
import  loginUtil
UsernameList = ['user1', 'user2']
passwordlist = ['password1', 'password2']
if  loginUtil.login(UsernameList, passwordlist, input("username: "), input(password: )):
    print('correct')
else: print('wrong')
```
sha256 encrypted
```python
import  loginUtil
UsernameList = ['user1', 'user2']
passwordlist = ['some sha256 encrypted password', 'another sha256 encrypted password']
if  loginUtil.secure.sha256.login(UsernameList, passwordlist, input("username: "), input(password: )):
    print('correct')
else: print('wrong')
```
base64 encryped
```python
import  loginUtil
UsernameList = ['user1', 'user2']
passwordlist = ['some base64 encrypted password', 'another base64 encrypted password']
if  loginUtil.secure.b64.login(UsernameList, passwordlist, input("username: "), input(password: )):
    print('correct')
else: print('wrong')
```