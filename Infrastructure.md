# Core

The core is the website to show all reports. It's the UI and API for the runners and consumers

# Runner

The runner is a service that runs on a VPS and is responsible for the plugins, those that generates reports. The runner will read messages from the queue, unpacks the code and run the plugins. It will know if all scripts have run successfully. The runner will be in a programming language that is meant to run continuously. This way, the plugins can be in any language.

After the runner knows that all steps have (successfully) been completed, it can cleanup the disk and report all results back to the core service through the API

# Plugins

The plugins can be written in any language as long as it can be called by a CLI command. It will get basic info of the plugin and that path where it's stored. It will create a report based on our [contract](https://github.com/wp-plugin-insights/core/wiki/Contract-for-a-runner-report).