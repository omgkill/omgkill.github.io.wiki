1. 使用docker部署gollum, dockerFile
    ```dockerfile
   FROM ruby:2.4.1-alpine
    MAINTAINER ilanni <ilanni@ilanni.com>
    RUN set -xe \
    && echo "https://mirrors.aliyun.com/alpine/v3.4/main" > /etc/apk/repositories \
    && echo "https://mirrors.aliyun.com/alpine/v3.4/community" >> /etc/apk/repositories \
    && apk --update add alpine-sdk icu-dev git rsync openssh \
    && gem install gollum github-markdown \
    && rm -rf /var/cache/apk/* \
    && mkdir -p /gollum/ \
    && git init /gollum/
    # Expose default gollum port 4567
    EXPOSE 4567
    
    ENTRYPOINT ["/usr/local/bundle/bin/gollum", "/gollum/"]
   ```
   - 另一个dockerfile
   ```dockerfile
      FROM ruby:2.4.1-alpine
      RUN apt-get -y update && apt-get -y install libicu-dev
      RUN gem install gollum
      RUN gem install github-markdown org-ruby
      # RUN gem install --pre gollum-rugged_adapter
      RUN apt-get -y install cmake
      RUN gem install gollum-rugged_adapter
      VOLUME /wiki
      WORKDIR /wiki
      CMD ["gollum", "--port", "80", "--adapter", "rugged", "--emoji", "--no-edit","--css","--js"]
      
      EXPOSE 80
   ```

2. 运行docker命令
   ```shell
    docker run -d -it --name gollum -p 8080:4567 --privileged=true -v /home/gg/wiki:/gollum/ d4fb7457295c  --allow-uploads --live-preview
   docker run -d -it --name gollum -p 8080:4567 -v /home/gg/wiki:/gollum/--privileged=true d4fb7457295c --allow-uploads --live-preview

   docker run -d -it --name gollum -p 80:80 -v /home/gg/wiki:/docs/ --privileged=true d4fb7457295c
    ```
3. 启动后会报错 git repository 没有权限，或者不是当前用户等 ，进入docker里
   - cd /wiki
   - 设置这个 git config --global --add safe.directory /wiki

参考文档：
1. https://www.ilanni.com/?p=13702