Welcome to the pal-tracker wiki!
1  touch build.gradle
    2  gradle wrapper --gradle-version 6.6.1 --distribution-type all
    3  git log --graph --decorate --oneline --all
    4  touch settings.gradle
    5  cf --help
    6  cf login
    7  cf target
    8  ./gradlew clean build
    9  cf push pal-tracker -p /home/ubuntu/workspace/pal-tracker/build/libs/pal-tracker.jar --random-route --no-start
   10  cf set-env pal-tracker JBP_CONFIG_OPEN_JDK_JRE '{ jre: { version: 11.+ } }'
   11  cf start pal-tracker
   12  git push origin head
   13  cd ..
   14  cd assignment-submission/
   15  git push origin head
   16  git push origin master
   17  git status
   18  git log --oneline --all --graph
   19  git checkout master
   20  git status
   21  git remote add origin https://github.com/nkhraizat/pal-tracker.git
   22  git branch -M main
   23  git push -u origin main
   24  cd..
   25  cd ..
   26  cd pal-tracker/
   27  git remote add origin https://github.com/nkhraizat/pal-tracker.git
   28  git branch -M main
   29  git push -u origin main
   30  git status
   31  git add .
   32  git commit -m "initial commit"
   33  git status
   34  git push origin master
   35  git push origin head
   36  git branch
   37  git checkout master
   38  git checkout -b master
   39  git push origin master
   40  git status
   41  git cherry-pick configuration-start
   42  git status
   43  git add .
   44  git status
   45  bootrun
   46  grandle bootrun
   47  ./gradle bootrun
   48  ./gradlew bootrun
   49  ./gradlew tasks
   50  ./gradlew clean
   51  WELCOME_MESSAGE=howdy ./gradlew bootRun
   52  bootRun.environment([
   53  ])
   54  test.environment([
   55  ])./gradlew bootRun
   56  ./gradlew bootRun
   57  WELCOME_MESSAGE=howdy ./gradlew bootRun
   58  ./gradlew bootRun
   59  WELCOME_MESSAGE=howdy ./gradlew bootRun
   60  ./gradlew bootRun
   61  ./gradlew bootRun --stacktrace
   62  ./gradlew bootRun --scan
   63  ./gradlew bootRun
   64  ./gradlew clean
   65  ./gradlew compilejava
   66  ./gradlew assemble
   67  ./gradlew test
   68  ./gradlew bootrun
   69  rm -rf .gradle
   70  jps -l
   71  kill 439559 433268
   72  kill 439201 439117
   73  jps -l
   74  kill -9
   75  kill -9 439117
   76  ./gradlew clean bootrun
   77  ./gradlew clean build
   78  ./gradlew bootrun
   79  git status
   80  git add .
   81  git status
   82  cf login
   83  git history
   84  history
   85  cf target
   86  cf start pal-tracker
   87  cf restart pal-tracker
   88  touch manifest.yml
   89  cf help
   90  cf --help
   91  cf delete
   92  cf d
   93  cf -d
   94  cf --d
   95  cf push
   96  git push origin head
   97  git add .
   98  git commit -m "Configuring an App lab commit"
   99  git status
  100  git push
  101  git branch
  102  got push origin master
  103  git push origin master
  104  cd ~/workspace/assignment-submission/
  105  ./gradlew cloudNativeDeveloperCloudFoundry -PserverUrl=https://pal-tracker-timely-turtle-qj.apps.evans.pal.pivotal.io
  106  cf apps
  107  history
  108  cf target
  109  cd ~/workspace/pal-tracker/
  110  git cherry-pick pipeline-start
  111  cd ~/workspace/assignment-submission/
  112  ./gradlew cloudNativeDeveloperCloudFoundry -PserverUrl=https://pal-tracker-timely-turtle-qj.apps.evans.pal.pivotal.io
  113  cf app
  114  cf help
  115  cf --help
  116  cf domains
  117  applications:
  118  - name: pal-tracker
  119  cf check-route pal-tracket-nader-khraizat
  120  cf check-route pal-tracket-nader-khraizat apps.evans.pal.pivotal.io
  121  git checkout .
  122  git add .
  123  cd ~/workspace/pal-tracker/
  124  git status
  125  git add .
  126  git commit -m "added manifest route"
  127  git status
  128  git checkout -
  129  git rebase master
  130  git push origin main
  131  git status
  132  git add .
  133  git commit -m "fixed route name"
  134  git push origin main
  135  git status
  136  cf domain
  137  cf domains
  138  cf push
  139  cf app
  140  cf apps
  141* 
  142* 
  143  cf apps
  144  curl pal-tracker-timely-turtle-qj.apps.evans.pal.pivotal.io
  145  git cherry-pick mvc-start
  146  git checkout .
  147  git cherry-pick mvc-start
  148  git status
  149  git checkout .
  150  git status
  151  ./gradlew clean complieTestJava
  152  ./gradlew clean compileTestJava
  153  git add .
  154  ./gradlew clean build
  155  clear
  156  ./gradlew clean build
  157  cf start
  158  cf push
  159  curl -v localhost:8080/time-entries
  160  curl -v -XPOST -H"Content-Type: application/json" localhost:8080/time-entries -d"{\"projectId\": 1, \"userId\": 2, \"date\": \"2019-01-01\", \"hours\": 8}"
  161* 
  162  curl -v -XPOST -H"Content-Type: application/json" localhost:8080/time-entries -d"{\"projectId\": 1, \"userId\": 2, \"date\": \"2019-01-01\", \"hours\": 8}"
  163  cf start pal-tracker
  164  curl -v -XPOST -H"Content-Type: application/json" localhost:8080/time-entries -d"{\"projectId\": 1, \"userId\": 2, \"date\": \"2019-01-01\", \"hours\": 8}"
  165  history
  166  git status
  167  git add .
  168  git commit -m "Create MVC"
  169  git status
  170  git push origin main
  171  cd ~/workspace/assignment-submission
  172  ./gradlew cloudNativeDeveloperRest -PserverUrl=http://pal-tracker-timely-turtle-qj.apps.evans.pal.pivotal.io
  173  cd ~/workspace/pal-tracker/
  174  git cherry-pick migration-start
  175  git status
  176  git config --global user.name Nader K
  177  git config --global user.email nkhraiza@ford.com
  178  git status
  179  cf marketplace
  180  cf create-service p.mysql
  181  cf create-service
  182  cf create-service p.mysql tracker-database
  183  cf create-service db-service p.mysql db-small tracker-database
  184  cf create-service p.mysql db-small tracker-database
  185  cf service trakcer-database
  186  cf service tracker-database
  187  mysql -uroot < databases/tracker/create_databases.sql
  188  flyway -url="jdbc:mysql://localhost:3306/tracker_dev" -locations=filesystem:databases/tracker clean migrate
  189  flyway -url="jdbc:mysql://localhost:3306/tracker_test" -locations=filesystem:databases/tracker clean migrate
  190  mysql -u tracker
  191  cf intstall-plugin -r CF-Community "mysql-plugin"
  192  cf install-plugin -r CF-Community "mysql-plugin"
  193  cf mysql tracker-database
  194  mysql -u tracker
  195  cf service
  196  cf services
  197  cf bind-service
  198  cf bind-service VCAP_SERVICES
  199  cf bind-service pal-tracker
  200  cf bind-service pal-tracker tracker-database
  201  cf restage pal-tracker
  202  cf env pal-tracker
  203  git add .
  204  git commit -m "created mysql database"
  205  git push origin main
  206  cd ~/workspace/assignment-submission
  207  cf apps
  208  cf restage pal-tracker
  209  cf env pal-tracker
  210  git add .
  211  git commit -m "fix name  database"
  212  cd ~/workspace/pal-tracker/
  213  git add .
  214  git commit -m "fix name  database"
  215  git push origin main
  216  cd ~/workspace/assignment-submission/
  217  cf apps
  218  cd ~/workspace/assignment-submission
  219  ./gradlew cloudNativeDeveloperDatabaseMigrations -PserverUrl=https://pal-tracker-timely-turtle-qj.apps.evans.pal.pivotal.io
  220  cd ~/workspace/pal-tracker/
  221  cf ssh pal-tracker -i 0
  222  mysql -uroot tracker-database
  223  mysql -uroot tracker
  224  mysql -uroot tracker_Dev
  225  mysql -uroot tracker_dev
  226  clean
  227* 
  228  cf restage pal-tracker
  229  cf env pal-tracker
  230  mysql -uroot tracker_dev
  231  git cherry-pick jdbc-start
  232  git config
  233  git config --get
  234  git config --global
  235  git config --get-all
  236  git status
  237  clear
  238  git checkout .
  239  git status
  240  git checkout .
  241  git cherry-pick jdbc-solution
  242  git status
  243  git cherry-pick --continue
  244  git status
  245  git add .
  246  git cherry-pick --continue
  247  git status
  248  git add .
  249  git commit -m "resole conflict"
  250  git status
  251  git add .
  252  git status
  253  git commit -m "resole conflict"
  254  git push 
  255  cf env pal-tracker
  256  ./gradlew clean build
  257  ./gradlew bootrun
  258  ./gradlew clean build
  259  mysql -uroot
  260  flyway -url="jdbc:mysql://localhost:3306/tracker_dev" -locations=filesystem:databases/tracker clean migrate
  261  flyway -url="jdbc:mysql://localhost:3306/tracker_test" -locations=filesystem:databases/tracker clean migrate
  262  mysql -uroot
  263  ./gradlew clean build
  264  cd ~/workspace/assignment-submission/
  265  ./gradlew cloudNativeDeveloperDatabaseAccess -PserverUrl=https://
  266  cf apps
  267  ./gradlew cloudNativeDeveloperDatabaseAccess -PserverUrl=https://pal-tracker-timely-turtle-qj.apps.evans.pal.pivotal.io
  268  git status
  269  cd ..
  270  cd pal-tracker/
  271  git status
  272  git log
  273  git push origin main -f
  274  git cherry-pick actuator-start
  275  git status
  276  git checkout .
  277  git cherry-pick actuator-start
  278  ./gradlew compileJava
  279  cf start
  280  ./gradlew bootRun
  281  ./gradlew clean build
  282  ./gradlew bootRun
  283  cf restart pal-tracker
  284  ./gradlew bootRun
  285  WELCOME_MESSAGE=howdy ./gradlew bootRun
  286  history
