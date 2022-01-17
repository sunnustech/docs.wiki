## git

### Mac

Open Terminal, type in `git` and press enter.

If you see a really long help message within the Terminal, you're good
to go.

Else, you might see this popup:

![git install prompt](images/git-auto.png)

In that case, simply click "Install".

## node

### Mac

#### Method 1: using brew

Install `brew` package manager, following instructions on [brew.sh][brew].

Use `brew` to install `n` (`n` is a node version manager)
```
brew install n
```
Then use `n` to install node version 16:
```
sudo n 16
```
This installs `npm` too. Use `npm` to install `yarn`:
```
sudo npm i -g yarn
```

## yarn

[brew]: https://brew.sh/

### Mac

Use `npm` to install `yarn`.

```
npm install -g yarn
```
