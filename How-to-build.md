This is how it's built:

```bash
git clone https://github.com/Micrufun/daw.git wfpl
cd wfpl
npm16 install --legacy-peer-deps
ls -lhrtc
```

There would be some errors without the `--legacy-peer-deps` option like [this](https://stackoverflow.com/a/64615583/3405291).

The folder `build` is created by `npm16 install` command. It contains the build output:

![image](https://user-images.githubusercontent.com/95064217/191240913-0605c26e-a044-4c3c-98d2-4ca5e37d575d.png)
