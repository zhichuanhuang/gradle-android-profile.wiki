打开.bash_profile

export PATH=${PATH}:/Users/hzc/android/sdk/platform-tools
export PATH=${PATH}:/Users/hzc/android/sdk/tools
export PATH=${PATH}:/Users/hzc/android/sdk/build-tools

GRADLE_HOME=/Users/hzc/.gradle/wrapper/dists/gradle-4.1-all/bzyivzo6n839fup2jbap0tjew/gradle-4.1
export GRADLE_HOME
export PATH=${PATH}:/Users/hzc/.gradle/wrapper/dists/gradle-4.1-all/bzyivzo6n839fup2jbap0tjew/gradle-4.1/bin

输入source ~/.bash_profile，更新文件
gradle -version
adb