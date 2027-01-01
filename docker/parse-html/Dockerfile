FROM ruby:4.0.10-bookworm

WORKDIR /usr/src/app
COPY Gemfile* .

RUN bundle install

COPY . .

# Run the web service on container startup.
ENTRYPOINT ["bundle", "exec", "functions-framework-ruby", "--target", "parse_html"]
