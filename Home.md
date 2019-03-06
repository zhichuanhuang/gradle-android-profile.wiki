打开.bash_profile

export PATH=${PATH}:/Users/hzc/android/sdk/platform-tools
export PATH=${PATH}:/Users/hzc/android/sdk/tools
export PATH=${PATH}:/Users/hzc/android/sdk/build-tools
export PATH=${PATH}:/Users/hzc/android/sdk/build-tools/26.0.2

GRADLE_HOME=/Users/hzc/.gradle/wrapper/dists/gradle-4.1-all/bzyivzo6n839fup2jbap0tjew/gradle-4.1
export GRADLE_HOME
export PATH=${PATH}:/Users/hzc/.gradle/wrapper/dists/gradle-4.1-all/bzyivzo6n839fup2jbap0tjew/gradle-4.1/bin

使命令生效，执行命令：source .bash_profile

gradle -version

adb

aapt -v