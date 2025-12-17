FROM quay.io/fluentd_elasticsearch/fluentd:v3.2.0
RUN echo "source 'https://mirrors.tuna.tsinghua.edu.cn/rubygems'" > Gemfile && gem install bundler

RUN gem install fluent=plugin-kafka -v 0.16.1 --no-document

#图方面这样下载的kafka插件。然后直接修改fluentd-daemonset.yaml文件中的镜像即可
#