1. Install Node.js 16.10.0 https://nodejs.org/dist/v16.10.0/node-v16.10.0-x64.msi and Ruby+DevKit 3.0.2-1 https://github.com/oneclick/rubyinstaller2/releases/download/RubyInstaller-3.0.2-1/rubyinstaller-devkit-3.0.2-1-x64.exe
2. Ruby component install screen, select 1 and enter, when done press enter again
3. Start the commmand prompt and install bundler using: "gem install bundler"
4. Install Smashing using: "gem install smashing"
5. Create new Smashing project using: "smashing new test-dashboard"
6. Go to the newly created project directory and add the following to the gemfile after gem 'smashing': "gem 'tzinfo-data'"
7. Also add: "ENV['TZ'] = 'Pacific/Auckland'" as the very first line to the config.ru file in the project directory - get the correct value for your zone from https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
8. Change to the new project directory and run: "bundle install"
9. Run "gem uninstall eventmachine" and select y to uninstall
10. Run "gem install eventmachine --platform=ruby"
11. Delete Gemfile.lock from the project directory
12. Run "smashing start"