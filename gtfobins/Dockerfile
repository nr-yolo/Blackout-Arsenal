FROM ruby:3.3.4

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Clone repo
RUN git clone https://github.com/GTFOBins/GTFOBins.github.io .

# Install bundler + dependencies
RUN gem install bundler
RUN bundle install

# Expose Jekyll port
EXPOSE 4000

# Run Jekyll server
CMD ["bundle", "exec", "jekyll", "serve", "--host=0.0.0.0", "--port=4000"]