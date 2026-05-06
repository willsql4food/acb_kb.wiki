# Group Permissions Model
## Role Based Access Control
### Model
``` mermaid
%%{ init: { 'flowchart': { 'curve': 'basis' } } }%%

flowchart LR

    classDef red      fill:#f66,color:#600,stroke:#600,stroke-width:4px;
    classDef blue     fill:#88f,color:#006,stroke:#006,stroke-width:4px;
    classDef green    fill:#6f6,color:#040,stroke:#040,stroke-width:4px;
    
    classDef yellow   fill:#ff6,color:#660,stroke:#660,stroke-width:4px;
    classDef mag      fill:#f4f,color:#404,stroke:#404,stroke-width:4px;
    classDef cyan     fill:#6ff,color:#066,stroke:#066,stroke-width:4px;

    classDef seagreen fill:#6f8,color:#153,stroke:#153,stroke-width:4px;
    classDef orange   fill:#fa0,color:#620,stroke:#620,stroke-width:4px;
    classDef gold     fill:#fd0,color:#750,stroke:#750,stroke-width:4px;
    classDef silver   fill:#cce,color:#335,stroke:#335,stroke-width:4px;
    classDef white    fill:#fff,color:#000,stroke:#000,stroke-width:4px;
    
    subgraph Role
        admin[\Administrator/]:::red
        write[\Writer/]:::blue
        read[\Viewer/]:::green
    end

    subgraph Permissions
        list{* List\n* Show All}:::cyan
        get{* Get\n* Read}:::yellow
        put{* Put\n* Write\n* Insert\n* Update}:::mag
        del{* Delete\n* Destroy}:::red
    end

    subgraph Permission Group
        subgraph Development
            admin_dev(DevAdmin_resource):::red
            write_dev(DevWriter_resource):::blue
            read_dev(DevReader_resource):::green
        end

        subgraph QA
            admin_qa(QaAdmin_resource):::red
            write_qa(QaWriter_resource):::blue
            read_qa(QaReader_resource):::green
        end

        subgraph Production
            admin_prd(PrdAdmin_resource):::red
            write_prd(PrdWriter_resource):::blue
            read_prd(PrdReader_resource):::green
        end
    end

    subgraph Teams
        team_edlh{{Team Enterprise\nData Lakehouse}}:::seagreen
        team_devops{{Team DevOps}}:::orange
        team_ecomm{{Team E-Commerce}}:::silver
        team_fpa{{Financial Planning\n& Analysis}}:::gold
    end

    subgraph People
        Rollin:::white
        Aziz:::white

        Rollin & Aziz --- team_ecomm

        Sanjeeva:::white
        Karthik:::white

        Sanjeeva & Karthik --- team_fpa

        Chris:::white
        Eric:::white

        Chris & Eric ----- team_edlh
    end

    admin & write & read -.- list
    admin & write & read --- get
    admin & write o--o put
    admin x==x del

    admin_dev & admin_qa & admin_prd --- admin
    write_dev & write_qa & write_prd --- write
    read_dev & read_qa & read_prd --- read

    team_edlh ---- admin_dev & write_qa & read_prd
    team_devops ==== admin_dev & admin_qa & admin_prd
    team_ecomm & team_fpa -..- read_qa & read_prd
```

### Example
Assume a *simplified* environment in each tier (DEV/QA/PRD) consisting of these resources:
* Azure Key Vault - kv-*env*-edlh
* Storage Account - sa*env*edlh
* Config Database - sqldb-*env*-load-control

The _Enterprise Data Lakehouse Team_ should be able to:
* _administer_ any EDLH resources in Development
* _edit_ any EDLH resources in QA
* _view_ any EDLH resources in PROD

The _DevOps Team_ should be able to administer each environment.

The _E-Commerce Team_ should be able to read from the storage accounts only in QA & Production

#### Teams & Permission Groups
``` mermaid
%%{ init: { 'flowchart': { 'curve': 'basis' } } }%%

flowchart LR

    classDef red      fill:#f66,color:#600,stroke:#600,stroke-width:4px;
    classDef blue     fill:#88f,color:#006,stroke:#006,stroke-width:4px;
    classDef green    fill:#6f6,color:#040,stroke:#040,stroke-width:4px;
    
    classDef yellow   fill:#ff6,color:#660,stroke:#660,stroke-width:4px;
    classDef mag      fill:#f4f,color:#404,stroke:#404,stroke-width:4px;
    classDef cyan     fill:#6ff,color:#066,stroke:#066,stroke-width:4px;

    classDef seagreen fill:#6f8,color:#153,stroke:#153,stroke-width:4px;
    classDef orange   fill:#fa0,color:#620,stroke:#620,stroke-width:4px;
    classDef gold     fill:#fd0,color:#750,stroke:#750,stroke-width:4px;
    classDef silver   fill:#cce,color:#335,stroke:#335,stroke-width:4px;
    classDef white    fill:#fff,color:#000,stroke:#000,stroke-width:4px;
    
    subgraph Permission Group
        subgraph Production
            admin_prd_kv(Admin_kv-prd-edlh):::red
            admin_prd_sa(Admin_saprdedlh):::red
            admin_prd_db(Admin_sqldb-prd-load-control):::red

            read_prd_kv(Read_kv-prd-edlh):::green
            read_prd_sa(Read_saprdedlh):::green
            read_prd_db(Read_sqldb-prd-load-control):::green
        end

        subgraph QA
            admin_qa_kv(Admin_kv-qa-edlh):::red
            admin_qa_sa(Admin_saqaedlh):::red
            admin_qa_db(Admin_sqldb-qa-load-control):::red

            write_qa_kv(Write_kv-qa-edlh):::blue
            write_qa_sa(Write_saqaedlh):::blue
            write_qa_db(Write_sqldb-qa-load-control):::blue

            read_qa_sa(Read_saqaedlh):::green
        end

        subgraph Development
            admin_dev_kv(Admin_kv-dev-edlh):::red
            admin_dev_sa(Admin_sadevedlh):::red
            admin_dev_db(Admin_sqldb-dev-load-control):::red
        end
    end

    subgraph Teams
        team_ecomm{{Team E-Commerce}}:::silver
        team_edlh{{Team Enterprise\nData Lakehouse}}:::seagreen
        team_devops{{Team DevOps}}:::orange
    end

    subgraph People
        Wesley:::white
        Naiman:::white
        Nick:::white

        Wesley & Naiman & Nick --- team_devops

        Rich:::white
        Carter:::white
        Chris:::white
        Eric:::white

        Rich & Carter & Chris & Eric --- team_edlh

        Rollin:::white
        Andrew:::white
        Aziz:::white

        Rollin & Andrew & Aziz --- team_ecomm
    end

    team_devops === admin_prd_kv === admin_prd_sa === admin_prd_db
    team_devops === admin_qa_kv === admin_qa_sa === admin_qa_db
    team_devops === admin_dev_kv === admin_dev_sa === admin_dev_db

    team_edlh --- read_prd_sa --- read_prd_kv --- read_prd_db
    team_edlh --- write_qa_sa --- write_qa_kv --- write_qa_db
    team_edlh --- admin_dev_kv --- admin_dev_sa --- admin_dev_db

    team_ecomm -.- read_prd_sa & read_qa_sa
    
```

#### Permission Groups & Roles
``` mermaid
%%{ init: { 'flowchart': { 'curve': 'basis' } } }%%

flowchart LR

    classDef red      fill:#f66,color:#600,stroke:#600,stroke-width:4px;
    classDef blue     fill:#88f,color:#006,stroke:#006,stroke-width:4px;
    classDef green    fill:#6f6,color:#040,stroke:#040,stroke-width:4px;
    
    classDef yellow   fill:#ff6,color:#660,stroke:#660,stroke-width:4px;
    classDef mag      fill:#f4f,color:#404,stroke:#404,stroke-width:4px;
    classDef cyan     fill:#6ff,color:#066,stroke:#066,stroke-width:4px;

    classDef seagreen fill:#6f8,color:#153,stroke:#153,stroke-width:4px;
    classDef orange   fill:#fa0,color:#620,stroke:#620,stroke-width:4px;
    classDef gold     fill:#fd0,color:#750,stroke:#750,stroke-width:4px;
    classDef silver   fill:#cce,color:#335,stroke:#335,stroke-width:4px;
    classDef white    fill:#fff,color:#000,stroke:#000,stroke-width:4px;
    
    subgraph Permission Group
        admin_ENV_kv(Admin_kv-ENV-edlh):::red
        admin_ENV_sa(Admin_saENVedlh):::red
        admin_ENV_db(Admin_sqldb-ENV-load-control):::red

        write_ENV_kv(Write_kv-ENV-edlh):::blue
        write_ENV_sa(Write_saENVedlh):::blue
        write_ENV_db(Write_sqldb-ENV-load-control):::blue

        read_ENV_kv(Read_kv-ENV-edlh):::green
        read_ENV_sa(Read_saENVedlh):::green
        read_ENV_db(Read_sqldb-ENV-load-control):::green
    end

    subgraph Roles
        subgraph Key Vault
            kvadmn{{"Key Vault\nAdministrator"}}:::red
            kvcerto{{"Key Vault\nCertificates Officer"}}:::yellow
            kvcro{{"Key Vault\nCrypto Officer"}}:::yellow
            kvso{{"Key Vault\nSecrets Officer"}}:::yellow
            kvcon{{"Key Vault\nContributor"}}:::blue
            kvcrenc{{"Key Vault\nCrypto Service\nEncryption User"}}:::green
            kvcru{{"Key Vault\nCrypto User"}}:::green
            kvrdr{{"Key Vault\nReader"}}:::green
            kvsu{{"Key Vault\nSecrets User"}}:::green

            kvadmn --- kvcerto & kvcro & kvso & kvcon
            kvcro --- kvcrenc & kvcru
            kvso --- kvsu
            kvcon --- kvrdr
        end

        subgraph Storage Account
            staadm{{Storage Blob\nData Contributor}}:::red
            stadel{{Storage Blob\nDelegator}}:::yellow
            staown{{Storage Blob\nData Owner}}:::blue
            stardr{{Storage Blob\nData Reader}}:::green

            staadm --- stadel 
            staadm --- staown --- stardr
        end

        subgraph Load Control DB
            dbo{{Database\nOwner}}:::red
            dbwrt{{Data\nWriter}}:::blue
            dbrdr{{Data\nReader}}:::green

            dbo --- dbwrt --- dbrdr
        end
    end

    admin_ENV_kv === kvadmn
    admin_ENV_sa === staadm
    admin_ENV_db === dbo

    write_ENV_kv ---- kvcon & kvcro & kvso & kvcerto
    write_ENV_sa ---- staown
    write_ENV_db ---- dbwrt

    read_ENV_kv -...-  kvcrenc & kvcru & kvsu & kvrdr
    read_ENV_sa -...- stardr
    read_ENV_db -...- dbrdr

```

#### For Consideration
``` mermaid
flowchart TB
    CEM_A1 & CEM_A2 & CEM_A3 --- Region_A --- Corporation
    CEM_B1 & CEM_B2 & CEM_B3 & CEM_B4 --- Region_B --- Corporation
    CEM_C1 & CEM_C2 --- Region_C --- Corporation
```

