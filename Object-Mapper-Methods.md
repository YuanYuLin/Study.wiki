busctl introspect xyz.openbmc_project.ObjectMapper /xyz/openbmc_project/object_mapper
```
NAME                                TYPE      SIGNATURE RESULT/VALUE FLAGS
org.freedesktop.DBus.Introspectable interface -         -            -
.Introspect                         method    -         s            -
org.freedesktop.DBus.Peer           interface -         -            -
.GetMachineId                       method    -         s            -
.Ping                               method    -         -            -
org.freedesktop.DBus.Properties     interface -         -            -
.Get                                method    ss        v            -
.GetAll                             method    s         a{sv}        -
.Set                                method    ssv       -            -
.PropertiesChanged                  signal    sa{sv}as  -            -
xyz.openbmc_project.ObjectMapper    interface -         -            -
.GetAncestors                       method    sas       a{sa{sas}}   -
.GetAssociatedSubTree               method    ooias     a{sa{sas}}   -
.GetAssociatedSubTreePaths          method    ooias     as           -
.GetObject                          method    sas       a{sas}       -
.GetSubTree                         method    sias      a{sa{sas}}   -
.GetSubTreePaths                    method    sias      as           -
```

busctl call xyz.openbmc_project.ObjectMapper /xyz/openbmc_project/object_mapper xyz.openbmc_project.ObjectMapper GetSubTree sias 'object path' depth ['interface']

busctl call xyz.openbmc_project.ObjectMapper /xyz/openbmc_project/object_mapper xyz.openbmc_project.ObjectMapper GetSubTreePaths sias 'object path' depth ['interface']

busctl call xyz.openbmc_project.ObjectMapper /xyz/openbmc_project/object_mapper xyz.openbmc_project.ObjectMapper GetObject sas 'object path' ['interface']