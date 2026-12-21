```mermaid
  C4Context
    title System Context diagram for KV Portfolio We Application
    Person(Visitor, "Visitor", "Employers, Recruiters, or Engineers")

    System_Boundary(s0, "Serverless Portfolio Web Application") {
      System(CloudFront, "CloudFront (CDN)", "Serves static pages to users using a global edge network.")

      System(Lambda, "Lambda", "Serverless compute service to handle events and API calls. Handles Score and Contact record validation logic before it is sent to the database.")

      System(S3, "S3 Bucket", "Bucket storage for static pages, including minigame logic.")

      SystemDb(Aurora, "Aurora Serverless v2", "Database to store Contact and Score records.")
    }

    Rel(CloudFront, Visitor, "Serves static webpages")
    Rel(Visitor, Lambda, "Submits Contact or Score record")
    Rel(S3, CloudFront, "Serves static webpages for propagation")
    Rel(Lambda, Aurora, "Reads and writes Score and Contact records")

    UpdateRelStyle(Visitor, Lambda, $offsetY="-60", $offsetX="-60")
    UpdateRelStyle(CloudFront, Visitor, $offsetY="50", $offsetX="-125")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")
```