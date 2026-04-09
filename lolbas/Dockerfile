FROM ruby:3.2

RUN apt-get update -qq && apt-get install -y \
    build-essential \
    nodejs \
    git \
    curl \
    gnupg \
    && mkdir -p /etc/apt/keyrings \
    && curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg \
       | gpg --dearmor -o /etc/apt/keyrings/yarn.gpg \
    && echo "deb [signed-by=/etc/apt/keyrings/yarn.gpg] https://dl.yarnpkg.com/debian stable main" \
       > /etc/apt/sources.list.d/yarn.list \
    && apt-get update -qq \
    && apt-get install -y yarn \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /site

RUN git clone https://github.com/LOLBAS-Project/LOLBAS-Project.github.io.git .

RUN gem install bundler && bundle install


EXPOSE 4000

CMD ["bundle", "exec", "jekyll", "serve", "--host", "0.0.0.0"]