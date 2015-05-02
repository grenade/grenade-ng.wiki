Git config for crappy proxy
```
set http_proxy=http://proxy.example.com:3128
set https_proxy=%http_proxy%
setx http_proxy %http_proxy%
setx https_proxy %http_proxy%
git config --system http.proxy %http_proxy%
git config --system https.proxy %http_proxy%
git config --system http.sslVerify false
git config --system https.sslVerify false
git config --system url.http://github.com/.insteadOf https://github.com/
git config --system url.http://github.com/.insteadOf git://github.com/
git config --system url.http://github.com/.insteadOf git@github.com:
```
Clone
```
git clone http://github.com/grenade/grenade-ng.git
cd grenade-ng
git submodule update --init --recursive
npm install --verbose # repeat if it errors. :)
bower update --verbose
```
Hack, hack, hack
```
grunt build
cd dist
git add .
git commit -m "dist submodule changes"
# if head is detached:
git checkout -b temp
git checkout -B master temp
git branch -d temp
# end: if head is detached
git push origin master

cd ..
git add .
git commit -m "master changes"
git push origin master --recurse-submodules=on-demand
```
