## What is this?

Maxwell can be installed via tarball, docker or homebrew.

## Give me an example.

By tarball:
```
curl -sLo - https://github.com/zendesk/maxwell/releases/download/v1.19.4/maxwell-1.19.4.tar.gz \
       | tar zxvf -
cd maxwell-1.19.4
bin/maxwell ...
```

Via docker:
```
docker pull zendesk/maxwell
docker run zendesk/maxwell bin/maxwell ...
```

Via homebrew:
```
brew install maxwell
```

## What else relates?
[Getting Started](getting-started)