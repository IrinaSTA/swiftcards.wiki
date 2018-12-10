# SwiftLint

## Installation

* Add 'SwiftLint' to the pod file and `pod install`.
* Add a shell script to the build phase of the project: "${PODS_ROOT}/SwiftLint/swiftlint" (I needed the quotation marks for it to work as my project directory had a space in).

## How to use it
* It's set up to run every time we build the project.
* Config goes in `.swiftlint.yml` in the root directory. Recommend using atom for this.
* Use `swiftlint autocorrect` to fix stuff (like rubocop -a).


## More Info:

https://github.com/realm/SwiftLint/blob/master/README.md