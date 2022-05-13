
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

## encrypting / hashing
### sha256:
hash one string:
```python
import loginUtil
loginUtil.secure.sha256.hash("whatever you want to hash")
```
hash an array of strings:
```python
import loginUtil
array = ['whatever', 'you', 'want to', 'hash']
loginUtil.secure.sha256.hasharray(array)
```
### base64:
encrypt one string:
```python
import loginUtil
loginUtil.secure.base64.encrypt("whatever you want to encrypt")
```
encode an array of strings:
```python
import loginUtil
array = ['whatever', 'you', 'want to', 'encode']
loginUtil.secure.base64.encodeArray(array)
```

