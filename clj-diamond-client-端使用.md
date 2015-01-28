- 在你的项目 `project.clj` 文件中加上

    `[clj-diamond/clj-diamond "0.1.1-SNAPSHOT"]`

    `:repositories {"avos" "http://maven.mei.fm/nexus/content/repositories/snapshots/"}`

    并确保你有一个 `server` 端


```clojure
      user=>(require '[clj-diamond.core :as cd])  
      ;;nil  
      user=>(cd/add-manager "DEFAULT_GROUP" "test")
      ;;nil
      user=>(println (cd/get-conf "DEFAULT_GROUP" "test"))
      ;;你 server 端的配置，如果不存在则返回 nil 。
```