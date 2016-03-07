## 準備
### Ubuntu

```bash
% sudo bash
# apt-get install ruby ruby-dev
# gem update --system
# gem install jekyll
# exit
```

## 翻訳作業

```
% git clone git@github.com:SWITCHSCIENCE/arduinohistory.github.io.git
% cd arduinohistory
% jekyll serve --watch --incremental
Configuration file: /home/sgk/arduinohistory/_config.yml
            Source: /home/sgk/arduinohistory
       Destination: /home/sgk/arduinohistory/_site
 Incremental build: disabled. Enable with --incremental
      Generating... 
                    done in 1.051 seconds.
 Auto-regeneration: enabled for '/home/sgk/arduinohistory'
Configuration file: /home/sgk/arduinohistory/_config.yml
    Server address: http://127.0.0.1:4000/
  Server running... press ctrl-c to stop.
```

あとはブラウザで`http://127.0.0.1:4000/`を開いた状態で、ファイルを編集する。
