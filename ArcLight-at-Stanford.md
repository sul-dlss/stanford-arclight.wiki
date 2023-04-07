# System diagram
```mermaid
flowchart LR
    archivesspace[(ArchivesSpace)]
    archivesspace --> |EAD XML files| traject{{Traject}}
    subgraph Data transformation & indexing
        traject --> solr[(Solr)]
    end
    subgraph Search & discovery
        solr --> arclight[ArcLight]
    end
  %% links to puppet configuration files
  click archivesspace "https://archivesspace.org/"
  click traject "https://github.com/traject/traject"
  click solr "https://solr.apache.org/"
  click arclight "https://sul-arclight-demo.stanford.edu/"
```