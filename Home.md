Welcome to the reading wiki!


- [http422|HTTP response 422 during tests from `web_registration_spec.rb` execution]

==HTTP response 422 during "spec/web_registration_spec.rb -e rq02" execution==
{{http422|HTTP response 422 during tests from `web_registration_spec.rb` execution}}
Some students experience getting HTTP response code 422 during tests from `web_registration_spec.rb` execution.
You can see something like this in your console:

> Failure/Error: expect(page.status_code).to be < 400

>        expected: < 400
>             got:   422
>      # ./spec/web_registration_spec.rb:41:in `block (3 levels) in <top (required)>'
>      # ./spec/web_registration_spec.rb:17:in `block (2 levels) in <top (required)>'

> Finished in 0.55082 seconds (files took 2.74 seconds to load)
> 1 example, 1 failure

> Failed examples:

> rspec ./spec/web_registration_spec.rb:35 # Module #3 Web Racer/Race Registration rq02 racer#create_entry route will > create a registration in the db

Adding following to your application controller will fix this error:
> # app/controllers/application_controller.rb
> protect_from_forgery with: :null_session