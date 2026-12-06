> [!NOTE]
> 120 MCQs, 60 minutes  
> But I missed 1 question (which was TOO easy), so there are only 119 here.
> 

**1. Why might an organization choose to replicate or deploy workloads across multiple AWS Regions?**

**A.** To eliminate all charges associated with data transfer and storage.

**B.** For disaster recovery, business continuity, and low-latency access for a global audience.

**C.** Because AWS mandates that every single account must utilize at least three active regions.

**D.** To bypass the need for IAM security policies and encryption at rest.

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** For disaster recovery, business continuity, and low-latency access for a global audience.

Triển khai ở nhiều AWS Region giúp duy trì hoặc khôi phục dịch vụ khi một Region gặp sự cố. Việc phục vụ người dùng từ Region gần họ hơn cũng giúp giảm độ trễ.
</details>

---

**2. How are Availability Zones within the same AWS Region typically connected to one another?**

**A.** With high-throughput, low-latency networking over fully redundant dedicated metro fiber.

**B.** Via shared public telecommunication copper trunk lines.

**C.** Through public internet connections using encrypted IPsec tunnels.

**D.** Using high-altitude commercial satellite links.

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** With high-throughput, low-latency networking over fully redundant dedicated metro fiber.

Các Availability Zone trong cùng một Region được nối bằng cáp quang chuyên dụng có đường dự phòng, giúp truyền dữ liệu với thông lượng cao và độ trễ thấp.
</details>

---

**3. What is the primary function of AWS Edge Locations and Points of Presence (PoPs)?**

**A.** To deliver content with low latency and cache data closer to end users via services like Amazon CloudFront.

**B.** To replace the need for AWS Regions in developing countries.

**C.** To host primary relational database engines for high-frequency transactional processing.

**D.** To provide underground cold storage vaults for magnetic tape archives.

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** To deliver content with low latency and cache data closer to end users via services like Amazon CloudFront.

CloudFront lưu nội dung trong bộ nhớ đệm tại các điểm biên (Edge Locations/PoPs) gần người dùng, giúp giảm độ trễ khi tải nội dung.
</details>

---

**4. Which AWS Regions are specifically designed to meet U.S. government regulatory and compliance requirements (such as FedRAMP and ITAR) and are physically isolated?**

**A.** AWS Wavelength Zones

**B.** AWS Edge Locations

**C.** AWS Local Zones

**D.** AWS GovCloud (US) Regions

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** AWS GovCloud (US) Regions

Các Region này được cô lập về mặt vật lý và được thiết kế để hỗ trợ các hệ thống nhạy cảm đáp ứng yêu cầu của chính phủ Hoa Kỳ, như FedRAMP High và ITAR.
</details>

---

**5. When selecting an AWS Region for a new workload, which of the following is typically the LEAST relevant factor?**

**A.** Compliance and data residency regulations (e.g., GDPR, HIPAA).

**B.** The exterior architectural paint color of the specific local AWS data center building.

**C.** Proximity to your end users to minimize network latency.

**D.** Availability of specific AWS services or instance families in that Region.

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** The exterior architectural paint color of the specific local AWS data center building.

Màu sơn bên ngoài trung tâm dữ liệu không ảnh hưởng đến độ trễ, khả năng đáp ứng yêu cầu tuân thủ hay tính sẵn có của dịch vụ AWS trong Region.
</details>

---

**6. Which of the following best describes an Availability Zone (AZ)?**

**A.** A software-defined firewall configuration applied at the VPC level.

**B.** One or more discrete data centers with redundant power, networking, and connectivity in a Region.

**C.** A global network of edge servers that deliver static files over the internet.

**D.** A single server rack dedicated exclusively to a single enterprise tenant.

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** One or more discrete data centers with redundant power, networking, and connectivity in a Region.

Một Availability Zone gồm một hoặc nhiều trung tâm dữ liệu riêng biệt trong cùng một Region, có hệ thống điện, mạng và kết nối dự phòng để duy trì hoạt động khi một thành phần gặp sự cố
</details>

---

**7. What is the best definition of an AWS Region?**

**A.** A virtual private network connection managed entirely on customer premises.

**B.** A content delivery network point of presence used solely for caching web images.

**C.** A single data center building located inside a corporate office park.

**D.** A physical location in the world with multiple, isolated Availability Zones.

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** A physical location in the world with multiple, isolated Availability Zones.

AWS Region là một khu vực địa lý gồm nhiều Availability Zone (AZ) độc lập. Sự tách biệt giữa các AZ giúp giới hạn ảnh hưởng khi một AZ gặp sự cố.
</details>

**8. A company wants to architect a web application so that it stays online even if an entire physical data center loses power. What is the recommended AWS approach?**

**A.** Run all instances on a single physical host to reduce network hops.

**B.** Deploy all compute resources in a single Availability Zone and take daily manual snapshots.

**C.** Deploy the application across multiple Availability Zones within the same Region.

**D.** Rely solely on diesel backup generators inside a single data center.

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Deploy the application across multiple Availability Zones within the same Region.

Các AZ có hệ thống điện độc lập. Khi một AZ mất điện, bộ cân bằng tải có thể chuyển lưu lượng sang các máy chủ còn hoạt động ở AZ khác.
</details>

---

**9. Which of the following is true regarding Amazon S3 Cross-Region Replication (CRR)?**

**A.** It deletes the source object immediately after the replication completes.

**B.** Source and destination buckets must reside in the exact same Availability Zone.

**C.** It automatically and asynchronously copies objects across S3 buckets in different AWS Regions.

**D.** CRR is only supported for files smaller than 10 megabytes.

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** It automatically and asynchronously copies objects across S3 buckets in different AWS Regions.

Sau khi cấu hình CRR, S3 tự động sao chép các đối tượng đủ điều kiện sang bucket đích ở Region khá**C.** Quá trình này diễn ra bất đồng bộ, nên thao tác ghi vào bucket nguồn không phải chờ bản sao hoàn tất.
</details>

---

**10. What are AWS Local Zones designed to provide for customers?**

**A.** Simulated sandbox environments for AWS certification practice exams.

**B.** AWS compute, storage, and database services placed closer to large population and industry centers.

**C.** A completely offline cloud environment that never connects to the internet.

**D.** Cold archival tape storage located in remote rural deserts.

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** AWS compute, storage, and database services placed closer to large population and industry centers.

AWS Local Zones đưa các dịch vụ tính toán, lưu trữ và cơ sở dữ liệu đến gần các trung tâm dân cư và công nghiệp, giúp ứng dụng phục vụ người dùng tại đó với độ trễ thấp.
</details>

---

**11. What is the recommended best practice regarding the AWS account root user after initial setup?**

**A.** Disable the root user multi-factor authentication (MFA) to prevent accidental lockouts.

**B.** Embed the root access keys directly inside the source code of all production applications.

**C.** Share the root user credentials with all senior system administrators for daily maintenance.

**D.** Lock away the root user credentials and use IAM users or roles for daily administrative tasks.

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Lock away the root user credentials and use IAM users or roles for daily administrative tasks.

Tài khoản root có toàn quyền, nên cần bảo vệ thông tin đăng nhập và chỉ dùng cho các tác vụ bắt buộc quyền root. Với công việc hằng ngày, hãy dùng danh tính IAM được cấp đúng quyền cần thiết.
</details>

---

**12. In AWS IAM, what type of document is used to formally define permissions by listing allowed or denied actions, resources, and conditions?**

**A.** A JSON-formatted policy document

**B.** An HTML configuration dashboard

**C.** A comma-separated values (CSV) credential file

**D.** An XML-based directory schema

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** A JSON-formatted policy document

Trong AWS IAM, policy là tài liệu JSON dùng Effect để cho phép hoặc từ chối, Action để chỉ định thao tác, Resource để chỉ định tài nguyên và Condition để đặt điều kiện áp dụng nếu cần.
</details>

---

**13. What happens by default if an IAM policy does not explicitly allow an action, but no explicit deny is present in any evaluated policy?**

**A.** The request is allowed only during standard business hours.

**B.** The request is automatically allowed.

**C.** The request is implicitly denied.

**D.** The request is forwarded to the root user for real-time approval.

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** The request is implicitly denied.

IAM mặc định từ chối yêu cầu nếu không có Allow rõ ràng trong các policy áp dụng. Việc không có Deny rõ ràng chưa đủ để được cấp quyền.
</details>

---

**14. An organization needs to grant temporary AWS permissions to an external application or an AWS service without sharing long-term access keys. Which IAM entity should they use?**

**A.** IAM Role

**B.** IAM Group

**C.** IAM User

**D.** Root User

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** IAM Role

Khi ứng dụng hoặc dịch vụ AWS được phép đảm nhận IAM Role (assume role), nó nhận thông tin xác thực có thời hạn để sử dụng các quyền của role mà không cần chia sẻ access key dài hạn.
</details>

---

**15. Which of the following credentials consists of an Access Key ID and a Secret Access Key used specifically for programmatic access via the AWS CLI or APIs?**

**A.** Management Console Password

**B.** IAM Access Keys

**C.** SSH Key Pair

**D.** X.509 Certificate

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** IAM Access Keys

Một bộ IAM Access Keys gồm Access Key ID và Secret Access Key, dùng để ký và xác thực các yêu cầu gửi qua AWS CLI hoặc API.
</details>

---

**16. Which IAM entity represents a person or application that interacts with AWS and has permanent long-term credentials?**

**A.** IAM User

**B.** IAM Role

**C.** IAM Group

**D.** IAM Policy

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** IAM User

IAM User đại diện cho một người hoặc ứng dụng truy cập AWS và có thể được cấp thông tin xác thực dài hạn, chẳng hạn như mật khẩu Console hoặc access key.
</details>

---

**17. What type of policy is created and managed by AWS, updated automatically when new features are released, and can be attached to multiple identities?**

**A.** Resource-based Policy

**B.** AWS Managed Policy

**C.** Inline Policy

**D.** Customer Managed Policy

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** AWS Managed Policy

AWS tạo và quản lý loại policy này. Khi AWS cập nhật policy, thay đổi tự động áp dụng cho mọi IAM user, group và role đã được gắn policy đó.
</details>

---

**18. What is the primary purpose of AWS Identity and Access Management (IAM)?**

**A.** To automatically encrypt all static files uploaded to Amazon S3 buckets.

**B.** To balance incoming web traffic across multiple Amazon EC2 virtual servers.

**C.** To protect against distributed denial-of-service (DDoS) attacks at the network layer.

**D.** To securely control access to AWS resources by managing users, groups, and permissions.

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** To securely control access to AWS resources by managing users, groups, and permissions.

IAM quản lý danh tính và quyền truy cập, giúp xác định ai được phép thực hiện thao tác nào trên tài nguyên AWS.
</details>

---

**19. Which security principle states that users and applications should only be granted the minimum necessary permissions required to perform their specific job tasks?**

**A.** The principle of least privilege

**B.** The principle of maximum throughput

**C.** The principle of global replication

**D.** The principle of shared responsibility

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** The principle of least privilege

Chỉ cấp cho người dùng và ứng dụng những quyền cần thiết để thực hiện nhiệm vụ của họ, nhằm giảm rủi ro từ quyền truy cập dư thừa.
</details>

---

**20. Which IAM feature adds an extra layer of protection on top of a standard username and password by requiring a unique code from a physical or virtual token?**

**A.** Single Sign-On (SSO)

**B.** Access Key Rotation

**C.** Key Management Service (KMS)

**D.** Multi-Factor Authentication (MFA)

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Multi-Factor Authentication (MFA)

MFA yêu cầu thêm một yếu tố xác thực ngoài mật khẩu, chẳng hạn như mã dùng một lần do thiết bị vật lý hoặc ứng dụng xác thực tạo ra.
</details>

---

**21. A customer wants to minimize costs for a non-urgent database backup verification workload that can tolerate arbitrary interruptions. Which EC2 instance purchasing option is most economical?**

**A.** Reserved Instances

**B.** On-Demand Instances

**C.** Dedicated Hosts

**D.** Spot Instances

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Spot Instances

Spot Instances dùng công suất EC2 dư thừa với giá chiết khấu. AWS có thể thu hồi instance khi cần công suất đó, nên lựa chọn này phù hợp với tác vụ kiểm tra bản sao lưu có thể bị gián đoạn và chạy lại.
</details>

---

**22. What type of pricing structure does AWS apply to multi-tier cloud storage services like Amazon S3, where the unit price per gigabyte drops as total storage volume increases?**

**A.** Per-request baseline subscription

**B.** Flat-fee resource indexing

**C.** Tiered volume discounting

**D.** Fixed-rate uniform allocation

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Tiered volume discounting

Dung lượng lưu trữ được chia thành các bậc. Phần dung lượng thuộc bậc cao hơn được tính với đơn giá trên mỗi GB thấp hơn.
</details>

---

**23. Which EC2 purchasing option requires a commit to a specific amount of compute usage (measured in $/hour) for a 1-year or 3-year term in exchange for substantial discounts?**

**A.** Savings Plans

**B.** Spot Instances

**C.** On-Demand Instances

**D.** Dedicated Instances

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Savings Plans

Bạn cam kết một mức chi tiêu cho tài nguyên tính toán, tính bằng USD/giờ, trong 1 hoặc 3 năm để được hưởng mức giá ưu đãi.
</details>

---

**24. Which AWS billing tool allows an administrator to set up custom alerts that trigger notification emails when cost forecasts exceed a specific dollar threshold?**

**A.** AWS Cost Explorer

**B.** Amazon CloudWatch Events

**C.** AWS License Manager

**D.** AWS Budgets

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** AWS Budgets

AWS Budgets cho phép đặt ngưỡng chi phí bằng USD và gửi email cảnh báo khi chi phí dự báo vượt ngưỡng đó.
</details>

---

**25. What is the primary function of the AWS Pricing Calculator?**

**A.** To audit an account for past billing errors and apply automated refunds.

**B.** To calculate real-time capital depreciation rates for local hardware infrastructure.

**C.** To issue official legal credit statements for unused account assets.

**D.** To model and estimate the prospective monthly cost of planned AWS architecture solutions.

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** To model and estimate the prospective monthly cost of planned AWS architecture solutions.

AWS Pricing Calculator ước tính chi phí hằng tháng trước khi triển khai, dựa trên các dịch vụ, cấu hình và mức sử dụng dự kiến.
</details>

---

**26. Under the AWS Consolidated Billing feature, how are multiple linked member accounts treated regarding volume discount pricing tiers?**

**A.** Volume discounts are completely disabled if an organization activates consolidated billing.

**B.** Linked member accounts are penalized with an additional management surcharge.

**C.** The total usage across all linked member accounts is aggregated together to reach volume pricing tiers faster.

**D.** Each individual account must meet the maximum volume criteria completely independently.

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** The total usage across all linked member accounts is aggregated together to reach volume pricing tiers faster.

AWS cộng dồn mức sử dụng đủ điều kiện của các tài khoản thành viên, giúp cả tổ chức dễ đạt các bậc có đơn giá thấp hơn.
</details>

---

**27. How does the scale of AWS's business infrastructure benefit its customers financially?**

**A.** By requiring customers to pay fixed overhead taxes.

**B.** By guaranteeing that every service remains completely free for the first calendar year.

**C.** Through economies of scale, which allow AWS to lower its own costs and pass savings to customers.

**D.** Through automated reduction of international internet provider fees.

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Through economies of scale, which allow AWS to lower its own costs and pass savings to customers.

Khi vận hành ở quy mô lớn, AWS có thể giảm chi phí trên mỗi đơn vị tài nguyên và chuyển một phần khoản tiết kiệm đó cho khách hàng qua mức giá thấp hơn.
</details>

---

**28. Which AWS tool provides users with comprehensive daily data reports detailing their active services, granular cost categories, and cost allocation tags?**

**A.** AWS Pricing Calculator

**B.** AWS Budgets

**C.** AWS Trusted Advisor

**D.** AWS Cost and Usage Report

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** AWS Cost and Usage Report

AWS CUR được cập nhật hằng ngày và cung cấp dữ liệu chi tiết về mức sử dụng và chi phí theo dịch vụ, tài nguyên và thẻ phân bổ chi phí.
</details>

---

**29. Which of the following is an example of an operational expense (OpEx) as opposed to a capital expense (CapEx) in cloud computing?**

**A.** Constructing a physical emergency backup power station for an on-premises data center.

**B.** Buying a multi-year commercial real estate lease for a private server building.

**C.** Purchasing physical servers for a local hardware rack.

**D.** Paying a monthly invoice for the actual compute hours consumed by on-demand virtual machines.

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Paying a monthly invoice for the actual compute hours consumed by on-demand virtual machines.

Đây là chi phí vận hành (OpEx) vì doanh nghiệp trả tiền hằng tháng theo số giờ máy ảo thực tế đã sử dụng.
</details>

---

**30. Which AWS pricing principle allows customers to pay only for the individual services they use, with no long-term contracts required?**

**A.** Pay-as-you-go pricing

**B.** Fixed monthly subscription pricing

**C.** All-upfront reserved pricing

**D.** Tiered volume discount pricing

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Pay-as-you-go pricing

Bạn chỉ trả tiền theo mức sử dụng thực tế của từng dịch vụ AWS mà không cần cam kết dài hạn.
</details>

---

**31. Which AWS storage service provides high-performance, block-level storage volumes designed for use with a single Amazon EC2 instance that requires low-latency, persistent root or data drives?**

**A.** Amazon Elastic File System (Amazon EFS)

**B.** Amazon S3 Glacier Flexible Retrieval

**C.** Amazon Elastic Block Store (Amazon EBS)

**D.** Amazon Simple Storage Service (Amazon S3)

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Amazon Elastic Block Store (Amazon EBS)

EBS cung cấp ổ đĩa dạng khối (block storage) có độ trễ thấp cho EC2. Có thể dùng EBS làm ổ khởi động hoặc ổ dữ liệu, và dữ liệu vẫn được giữ khi instance dừng.
</details>

---

**32. A compliance regulation requires an organization to store data in a way that prevents it from being deleted or overwritten by anyone, including administrative root users, for a fixed period of 5 years. Which feature should be used?**

**A.** Amazon S3 Object Lock in Compliance Mode

**B.** Amazon S3 Lifecycle Transitions

**C.** Amazon EBS Snapshots

**D.** Amazon EFS Lifecycle Management

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Amazon S3 Object Lock in Compliance Mode

Đặt thời hạn lưu giữ 5 năm ở chế độ Compliance. Trong thời gian đó, ngay cả người dùng root cũng không thể xóa hay ghi đè phiên bản đối tượng được bảo vệ, hoặc rút ngắn thời hạn lưu giữ.
</details>

---

**33. What is the availability and durability design benchmark for standard data stored in Amazon Simple Storage Service (Amazon S3)?**

**A.** 99.999999999% (11 9s) durability of objects over a given year

**B.** 99.99% availability and 99.9% durability

**C.** 99.9999999% availability over multiple regions

**D.** 99.9% durability over a given year

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** 99.999999999% (11 9s) durability of objects over a given year

A nêu đúng độ bền dữ liệu (durability). Đề hỏi cả hai chỉ số, nhưng không có lựa chọn nào nêu đúng cả hai. S3 Standard được thiết kế với 99.999999999% độ bền và 99.99% độ sẵn sàng (availability).
</details>

---

**34. A multi-node web server application requires a shared storage solution that can be attached to hundreds of Amazon EC2 instances simultaneously using the Network File System (NFSv4) protocol. Which service fits this requirement?**

**A.** Amazon Elastic Block Store (Amazon EBS)

**B.** Amazon S3 Glacier Deep Archive

**C.** Amazon EC2 Instance Store

**D.** Amazon Elastic File System (Amazon EFS)

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Amazon Elastic File System (Amazon EFS)

EFS cung cấp hệ thống tệp dùng chung qua NFSv4, cho phép hàng trăm EC2 instance gắn và truy cập cùng một hệ thống tệp đồng thời.
</details>

---

**35. Which storage tier is recommended for data with unpredictable or changing access patterns, as it automatically shifts files to cost-effective tiers without operational overhead or retrieval fees?**

**A.** Amazon S3 Glacier Flexible Retrieval

**B.** Amazon S3 Intelligent-Tiering

**C.** Amazon S3 One Zone-IA

**D.** Amazon S3 Standard-IA

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** Amazon S3 Intelligent-Tiering

S3 tự động chuyển đối tượng giữa các bậc lưu trữ dựa trên tần suất truy cập để tối ưu chi phí. Lớp này không tính phí truy xuất và có phí giám sát, tự động hóa cho các đối tượng đủ điều kiện.
</details>

---

**36. What is the primary characteristics of an Amazon EC2 Instance Store volume compared to an Amazon EBS volume?**

**A.** It provides long-term preservation for transactional database transaction logs.

**B.** It can be detached from one instance and attached to another at any time.

**C.** It is ephemeral physical storage that is lost if the instance stops or terminates.

**D.** It automatically replicates data across multiple physical Availability Zones.

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** It is ephemeral physical storage that is lost if the instance stops or terminates.

Instance Store là bộ lưu trữ tạm thời trên máy chủ vật lý chạy EC2. Dữ liệu vẫn còn khi reboot, nhưng sẽ mất khi stop hoặc terminate instance.
</details>

---

**37. Which Amazon S3 archival storage class offers the lowest cost for long-term data preservation where retrieval times can safely range between 12 to 48 hours?**

**A.** Amazon S3 Intelligent-Tiering

**B.** Amazon S3 Standard-Infrequent Access (S3 Standard-IA)

**C.** Amazon S3 Glacier Instant Retrieval

**D.** Amazon S3 Glacier Deep Archive

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Amazon S3 Glacier Deep Archive

Đây là lớp lưu trữ có chi phí thấp nhất của S3, phù hợp với dữ liệu lưu trữ dài hạn, hiếm khi truy cập và có thể chờ 12–48 giờ để khôi phục.
</details>

---

**38. Which feature allows users to automate the transition of objects between different Amazon S3 storage classes (e.g., from S3 Standard to S3 Glacier) based on the age of the file?**

**A.** Amazon S3 Cross-Region Replication

**B.** Amazon S3 Object Locking

**C.** Amazon S3 Lifecycle configurations

**D.** Amazon S3 Event Notifications

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Amazon S3 Lifecycle configurations

Quy tắc Lifecycle cho phép S3 tự động chuyển đối tượng sang lớp lưu trữ khác sau số ngày đã định, ví dụ từ S3 Standard sang S3 Glacier sau 90 ngày.
</details>

---

**39. What type of storage model does Amazon Simple Storage Service (Amazon S3) use to manage files?**

**A.** Block storage organized by sectors and tracks

**B.** Tape-based storage organized by sequential physical blocks

**C.** Object storage organized by unique keys within flat buckets

**D.** File storage organized in a traditional hierarchical directory tree

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Object storage organized by unique keys within flat buckets

Amazon S3 lưu mỗi tệp dưới dạng một đối tượng (object), được xác định bằng một key duy nhất trong bucket. Các thư mục hiển thị trong bucket thông thường được mô phỏng bằng tiền tố của key.
</details>

---

**40. Which component of an Amazon VPC is used to connect a private subnet's resources to the internet while preventing the internet from initiating a connection back to them?**

**A.** Virtual Private Gateway

**B.** Internet Gateway

**C.** NAT Gateway

**D.** Customer Gateway

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** NAT Gateway

Public NAT Gateway cho phép tài nguyên trong private subnet chủ động kết nối ra Internet và nhận phản hồi. Các máy bên ngoài không thể khởi tạo kết nối mới vào những tài nguyên đó qua NAT Gateway.
</details>

---

**41. In Amazon CloudFront, what is the term used to describe the location where your original, definitive version of web content is hosted (such as an Amazon S3 bucket or an HTTP web server)?**

**A.** Origin Server

**B.** Cache Distribution

**C.** Point of Presence

**D.** Edge Server

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Origin Server

Trong CloudFront, origin là nguồn chứa nội dung gốc, chẳng hạn như bucket S3 hoặc máy chủ HTTP. Khi nội dung chưa có trong bộ nhớ đệm, CloudFront lấy nội dung từ origin.
</details>

---

**42. What is the primary purpose of an Amazon Virtual Private Cloud (VPC)?**

**A.** To provide automated content delivery and edge caching for static website assets.

**B.** To manage cryptographic keys and secrets for multi-tenant applications.

**C.** To provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network.

**D.** To balance incoming traffic across a fleet of dynamic web application servers.

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** To provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network.

Amazon VPC cho phép bạn triển khai tài nguyên AWS trong một mạng ảo được cô lập về mặt logic, nơi bạn có thể tự cấu hình dải địa chỉ IP, subnet và bảng định tuyến.
</details>

---

**43. Which stateless security component operates at the subnet level within an Amazon VPC to evaluate inbound and outbound traffic flows?**

**A.** AWS Shield

**B.** Network Access Control List (NACL)

**C.** Security Group

**D.** Amazon Inspector

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** Network Access Control List (NACL)

NACL lọc lưu lượng vào và ra ở cấp subnet. Vì NACL không theo dõi trạng thái kết nối (stateless), lưu lượng phản hồi cũng cần quy tắc cho phép riêng ở chiều ngược lại.
</details>

---

**44. A company needs to establish a highly secure, private, dedicated physical network connection from their on-premises data center directly to AWS, bypassing the public internet completely. Which service should they choose?**

**A.** AWS Site-to-Site VPN

**B.** Amazon VPC Peering

**C.** AWS Client VPN

**D.** AWS Direct Connect

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** AWS Direct Connect

AWS Direct Connect thiết lập đường kết nối mạng chuyên dụng giữa trung tâm dữ liệu của doanh nghiệp và AWS, cho phép lưu lượng đi qua đường riêng mà không qua Internet công cộng.
</details>

---

**45. What is the primary distinction between a public subnet and a private subnet inside an Amazon VPC?**

**A.** A public subnet includes a routing table entry directed toward an Internet Gateway, while a private subnet does not.

**B.** A public subnet requires multi-factor authentication (MFA) to access, while a private subnet relies on standard passwords.

**C.** A public subnet can only host compute resources, while a private subnet can only host storage databases.

**D.** A public subnet automatically encrypts data at rest, while a private subnet does not.

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** A public subnet includes a routing table entry directed toward an Internet Gateway, while a private subnet does not.

Bảng định tuyến của public subnet có tuyến trực tiếp đến Internet Gateway (IGW). Private subnet không có tuyến trực tiếp đó, nhưng có thể kết nối ra Internet qua NAT Gateway.
</details>

---

**46. What is the primary function of Amazon CloudFront within the AWS Global Infrastructure?**

**A.** To cache and deliver static and dynamic web content to global users with low latency using Edge Locations.

**B.** To establish an encrypted VPN tunnel between two distinct corporate offices.

**C.** To automatically scale up EC2 instances based on current CPU utilization.

**D.** To route programmatic database queries to the nearest read-replica instance.

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** To cache and deliver static and dynamic web content to global users with low latency using Edge Locations.

CloudFront là mạng phân phối nội dung (CDN) của AWS. Nó phục vụ nội dung qua các Edge Location gần người dùng và lưu đệm nội dung đủ điều kiện, giúp giảm độ trễ.
</details>

---

**47. A developer wants to restrict access to premium content delivered via an Amazon CloudFront distribution so that only paid subscribers can access specific files. Which feature should they implement?**

**A.** CloudFront Origin Shield

**B.** CloudFront Signed URLs or Signed Cookies

**C.** CloudFront Cache Behaviors

**D.** Amazon VPC Peering Connections

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** CloudFront Signed URLs or Signed Cookies

Sau khi xác minh người dùng đã đăng ký trả phí, ứng dụng cấp URL hoặc cookie đã ký có thời hạn. CloudFront kiểm tra chữ ký trước khi cho phép truy cập tệp được bảo vệ.
</details>

---

**48. Which AWS service allows you to connect two distinct Amazon VPCs together using private IP addresses so they can route traffic between each other as if they were on the same network?**

**A.** Amazon VPC Peering

**B.** AWS Internet Gateway

**C.** AWS Direct Connect

**D.** Amazon CloudFront

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Amazon VPC Peering

VPC Peering tạo kết nối trực tiếp giữa hai VPC, cho phép tài nguyên ở mỗi VPC giao tiếp với nhau bằng địa chỉ IP riêng thông qua các tuyến được cấu hình trong bảng định tuyến.
</details>

---

**49. Which of the following statements accurately describes a difference between Security Groups and Network Access Control Lists (NACLs)?**

**A.** Security Groups are stateful and operate at the instance level, whereas NACLs are stateless and operate at the subnet level.

**B.** Security Groups apply to entire VPCs, whereas NACLs apply only to single virtual network interfaces.

**C.** Security Groups support explicit deny rules, whereas NACLs only support allow rules.

**D.** Security Groups are stateless, whereas NACLs are stateful.

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Security Groups are stateful and operate at the instance level, whereas NACLs are stateless and operate at the subnet level.

Security Group áp dụng ở cấp instance và tự động cho phép lưu lượng phản hồi của kết nối đã được cho phép. NACL áp dụng ở cấp subnet và cần quy tắc riêng để cho phép lưu lượng phản hồi.
</details>

---

**50. What is the primary purpose of provisioning an Amazon RDS Read Replica?**

**A.** To act as a synchronous backup target for disaster recovery events.

**B.** To scale up write capacity by processing concurrent transactional workloads.

**C.** To prevent structural modifications to the database schema.

**D.** To offload read workloads from the primary database instance and improve application performance.

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** To offload read workloads from the primary database instance and improve application performance.

Ứng dụng có thể chuyển các truy vấn đọc như SELECT sang Read Replica, giúp giảm tải cho cơ sở dữ liệu chính và cải thiện hiệu năng khi có nhiều yêu cầu đọc.
</details>

---

**51. How does data replication function between the primary instance and a standby instance in a standard Amazon RDS Multi-AZ deployment?**

**A.** Data is replicated across different Availability Zones.

**B.** Data is replicated across different AWS Regions.

**C.** Data is replicated within the exact same data center facility.

**D.** Data is replicated via daily manual point-in-time snapshots.

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Data is replicated across different Availability Zones.

Trong triển khai RDS Multi-AZ với một standby, dữ liệu được sao chép đồng bộ từ instance chính sang standby ở AZ khác trong cùng Region. Nếu instance chính gặp sự cố, RDS có thể tự động chuyển sang standby.
</details>

---

**52. Which of the following relational database engines is NOT natively supported by Amazon Relational Database Service (Amazon RDS)?**

**A.** PostgreSQL

**B.** Oracle

**C.** MongoDB

**D.** MySQL

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** MongoDB

MongoDB là cơ sở dữ liệu NoSQL dạng tài liệu. Amazon RDS hỗ trợ các hệ quản trị cơ sở dữ liệu quan hệ như PostgreSQL, Oracle và MySQL.
</details>

---

**53. What happens to your manual database snapshots when an Amazon RDS database instance is deleted?**

**A.** They are automatically archived to a public GitHub repository.

**B.** They are retained in the account until explicitly deleted by the user.

**C.** They are converted into dynamic Amazon DynamoDB tables.

**D.** They are permanently deleted along with the instance.

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** They are retained in the account until explicitly deleted by the user.

Khi bạn xóa RDS instance, các snapshot tạo thủ công vẫn được giữ trong tài khoản và có thể dùng để khôi phục cơ sở dữ liệu sau này.
</details>

---

**54. A company requires their Amazon RDS database to automatically switch to a standby instance in another Availability Zone without administrative intervention if the primary data center fails. Which feature provides this functionality?**

**A.** AWS Database Migration Service (AWS DMS)

**B.** Multi-AZ Deployment

**C.** Automated Snapshots

**D.** Read Replicas

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** Multi-AZ Deployment

RDS duy trì một standby ở Availability Zone khác trong cùng Region. Nếu instance chính gặp sự cố, RDS tự động chuyển sang standby (failover) mà không cần quản trị viên can thiệp.
</details>

---

**55. An administrator wants to estimate or plan for future scale requirements by reviewing the CPU usage, database connections, and freeable memory of an Amazon RDS instance. Which native AWS service receives these metrics automatically?**

**A.** Amazon CloudWatch

**B.** AWS Config

**C.** Amazon Inspector

**D.** AWS Trusted Advisor

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Amazon CloudWatch

Amazon RDS tự động gửi các chỉ số như mức sử dụng CPU (CPUUtilization), số kết nối (DatabaseConnections) và bộ nhớ khả dụng (FreeableMemory) đến CloudWatch. Quản trị viên có thể xem xu hướng của các chỉ số này để lập kế hoạch mở rộng.
</details>

---

**56. A developer needs to modify an active Amazon RDS instance configuration to increase the allocated storage. Which parameter should they use in the AWS Management Console or AWS CLI to ensure the changes take effect immediately instead of during the next scheduled maintenance window?**

**A.** `--apply-immediately`

**B.** `--force-update`

**C.** `--execute-now`

**D.** `--maintenance-window immediate`

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** `--apply-immediately`

Dùng cờ `--apply-immediately` trong AWS CLI hoặc chọn Apply immediately trong Console để RDS áp dụng thay đổi dung lượng sớm nhất có thể, không chờ đến kỳ bảo trì tiếp theo.
</details>

---

**57. Which Amazon RDS database engine is a cloud-native, relational option designed by AWS that offers up to five times the throughput of standard MySQL and automatically scales storage up to 128 TiB?**

**A.** Amazon Redshift

**B.** Amazon DynamoDB

**C.** MariaDB

**D.** Amazon Aurora

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Amazon Aurora

Aurora là hệ quản trị cơ sở dữ liệu quan hệ do AWS thiết kế, tương thích với MySQL và PostgreSQL, có khả năng tự mở rộng dung lượng lưu trữ. 128 TiB là giới hạn cũ nêu trong đề. Các phiên bản được hỗ trợ hiện có thể mở rộng đến 256 TiB.
</details>

---

**58. Under the AWS Shared Responsibility Model, which of the following tasks is the responsibility of AWS when using Amazon RDS?**

**A.** Managing user access permissions and database account roles.

**B.** Configuring firewall rules inside application Security Groups.

**C.** Optimizing relational database query indexes.

**D.** Operating system patching and underlying hardware maintenance

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Operating system patching and underlying hardware maintenance

Với Amazon RDS, AWS chịu trách nhiệm vá hệ điều hành của DB instance và bảo trì phần cứng bên dưới.
</details>

---

**59. Which of the following storage options for Amazon RDS is best suited for high-performance, intensive I/O workloads, such as large analytical or transactional databases with strict performance requirements?**

**A.** Amazon S3 Standard-IA

**B.** Magnetic Storage

**C.** Provisioned IOPS SSD (`io1`/`io2`)

**D.** General Purpose SSD (`gp3`)

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Provisioned IOPS SSD (`io1`/`io2`)

Loại ổ này cho phép chỉ định số thao tác đọc/ghi mỗi giây (IOPS) và cung cấp hiệu năng ổn định với độ trễ thấp, phù hợp với cơ sở dữ liệu có tải I/O cao.
</details>

---

**60. Which AWS service provides a fully managed, production-ready environment for running and orchestrating Kubernetes containers without needing to install or operate your own Kubernetes control plane?**

**A.** Amazon Elastic Container Service (Amazon ECS)

**B.** AWS Elastic Beanstalk

**C.** Amazon Elastic Kubernetes Service (Amazon EKS)

**D.** AWS App Runner

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Amazon Elastic Kubernetes Service (Amazon EKS)

AWS quản lý Kubernetes control plane, nên bạn có thể triển khai và điều phối container mà không cần tự vận hành control plane.
</details>

---

**61. Where should a developer store, manage, and deploy Docker container images securely within the AWS Cloud?**

**A.** Amazon S3 Glacier

**B.** AWS CodeCommit

**C.** Amazon Elastic Container Registry (Amazon ECR)

**D.** Amazon Elastic Block Store (Amazon EBS)

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Amazon Elastic Container Registry (Amazon ECR)

ECR là kho lưu trữ và quản lý Docker image. Bạn có thể dùng IAM để kiểm soát quyền truy cập và tải image về khi triển khai.
</details>

---

**62. Under what condition does AWS Lambda charge you for its compute execution time?**

**A.** Only when the function is actively triggered and executing code, measured in milliseconds.

**B.** Based on a flat, fixed monthly subscription fee regardless of usage.

**C.** Based on the total size of the deployment package uploaded to the console.

**D.** Continuously for every hour the serverless function remains deployed in the account.

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Only when the function is actively triggered and executing code, measured in milliseconds.

Với Lambda on-demand, phí thực thi dựa trên thời lượng xử lý mỗi lần gọi hàm, làm tròn lên đến mili giây gần nhất, và lượng bộ nhớ được cấp.
</details>

---

**63. What container orchestration platform is native to AWS and supports deep, seamless out-of-the-box integration with other AWS core features like IAM, CloudWatch, and VPC?**

**A.** Docker Swarm

**B.** Amazon Elastic Container Service (Amazon ECS)

**C.** Apache Mesos

**D.** Kubernetes

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** Amazon Elastic Container Service (Amazon ECS)

ECS là dịch vụ điều phối container của AWS, tích hợp với IAM để phân quyền, CloudWatch để giám sát và VPC để cấu hình mạng.
</details>

---

**64. A developer needs to deploy a standard web application quickly without learning about underlying cloud infrastructure details like load balancers, auto-scaling groups, or server provisioning. They just want to upload their Java or Node.js code package. Which service is best suited for this?**

**A.** Amazon Elastic Kubernetes Service (Amazon EKS)

**B.** AWS Elastic Beanstalk

**C.** Amazon EC2

**D.** AWS Lambda

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** AWS Elastic Beanstalk

Bạn tải gói mã Java hoặc Node.js lên, còn Elastic Beanstalk lo triển khai, cấp phát máy chủ, cân bằng tải và tự động mở rộng.
</details>

---

**65. What is a primary functional benefit of using AWS Fargate compared to an Amazon EC2 launch type for container deployment?**

**A.** Fargate reduces the cost of long-term archival tape storage backups.

**B.** Fargate offers direct root SSH access to the underlying physical server host.

**C.** Fargate provides built-in global content delivery network caching at the edge.

**D.** Fargate eliminates the operational overhead of scaling, patching, and securing underlying EC2 instances.

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Fargate eliminates the operational overhead of scaling, patching, and securing underlying EC2 instances.

Fargate chạy container theo mô hình serverless. AWS quản lý công suất và vá hệ điều hành của máy chủ bên dưới, nên bạn không phải tự vận hành các EC2 instance đó.
</details>

---

**66. Which AWS service allows you to provision resizable virtual servers in the cloud, giving you full control over the underlying operating system, networking, and storage?**

**A.** AWS Elastic Beanstalk

**B.** Amazon Elastic Compute Cloud (Amazon EC2)

**C.** AWS Lambda

**D.** Amazon Elastic Container Service (Amazon ECS)

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** Amazon Elastic Compute Cloud (Amazon EC2)

EC2 cung cấp máy chủ ảo có thể thay đổi cấu hình. Bạn có thể chọn hệ điều hành và tự cấu hình mạng, bộ nhớ lưu trữ.
</details>

---

**67. Which EC2 instance feature allows you to define a template that specifies the Amazon Machine Image (AMI), instance type, and network configurations to automate identical multi-instance scaling events?**

**A.** EC2 Launch Templates

**B.** EC2 Instance Placement Groups

**C.** Amazon Machine Image Registry

**D.** EC2 Dedicated Hosts

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** EC2 Launch Templates

Launch Template lưu sẵn AMI, loại instance và cấu hình mạng để các instance mới được khởi chạy với cùng cấu hình khi mở rộng.
</details>

---

**68. A company wants to deploy a Dockerized application using Amazon Elastic Container Service (Amazon ECS) but does not want to provision, manage, or scale any underlying virtual server instances. Which launch type should they choose?**

**A.** AWS Fargate

**B.** AWS Elastic Beanstalk

**C.** Amazon EC2 Launch Type

**D.** Amazon EKS Anywhere

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** AWS Fargate

Fargate chạy container trên ECS với hạ tầng do AWS quản lý, nên bạn không cần tự cấp phát, vận hành hay mở rộng các máy chủ ảo bên dưới.
</details>

---

**69. Which of the following best describes AWS Lambda?**

**A.** A container orchestration service designed exclusively for running Kubernetes clusters.

**B.** A virtual machine deployment tool that requires manual operating system patching.

**C.** A serverless compute service that runs code in response to events and automatically manages the underlying compute resources.

**D.** A managed service used to host Docker containers on bare-metal hardware.

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** A serverless compute service that runs code in response to events and automatically manages the underlying compute resources.

AWS Lambda chạy mã khi có sự kiện kích hoạt. AWS tự cấp phát và quản lý tài nguyên tính toán bên dưới.
</details>

---

**70. Which Auto Scaling setting determines the absolute minimum number of running EC2 instances that the group will maintain, even if traffic drops to zero?**

**A.** Maximum Capacity

**B.** Desired Capacity

**C.** Minimum Capacity

**D.** Target Allocation Pool

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Minimum Capacity

Đây là giới hạn dưới của nhóm Auto Scaling. Khi lưu lượng giảm, nhóm chỉ tự thu nhỏ đến mức tối thiểu đã đặt.
</details>

---

**71. An administrator wants an Amazon EC2 Auto Scaling group to automatically add or remove instances based on the real-time average CPU utilization of the fleet. Which component must be configured to trigger this scaling event?**

**A.** AWS Systems Manager Parameter

**B.** Amazon Route 53 Health Check

**C.** Amazon CloudWatch Alarm

**D.** Amazon EventBridge Rule

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Amazon CloudWatch Alarm

CloudWatch Alarm kích hoạt chính sách thêm hoặc bớt instance dựa trên CPU trung bình của nhóm. Nếu dùng target tracking, EC2 Auto Scaling tự tạo và quản lý các alarm này.
</details>

---

**72. By default, standard monitoring in Amazon CloudWatch automatically collects metrics from Amazon EC2 instances at what time interval?**

**A.** 10-second intervals

**B.** 5-minute intervals

**C.** 15-minute intervals

**D.** 1-minute intervals

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** 5-minute intervals

Với chế độ giám sát cơ bản mặc định, EC2 gửi các chỉ số chuẩn như CPU và lưu lượng mạng đến CloudWatch mỗi 5 phút.
</details>

---

**73. What is the primary difference in scope between Amazon EC2 Auto Scaling and AWS Auto Scaling?**

**A.** Amazon EC2 Auto Scaling is a stateless network service, while AWS Auto Scaling is a stateful database optimization layer.

**B.** Amazon EC2 Auto Scaling can scale resources across multiple cloud providers, while AWS Auto Scaling is locked to a single AWS account.

**C.** Amazon EC2 Auto Scaling manages container tasks, while AWS Auto Scaling manages physical server hardware.

**D.** Amazon EC2 Auto Scaling dynamically sizes fleets of EC2 instances only, while AWS Auto Scaling acts as a unified service to manage scaling for multiple resources including EC2, DynamoDB, Amazon Aurora, and ECS.

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Amazon EC2 Auto Scaling dynamically sizes fleets of EC2 instances only, while AWS Auto Scaling acts as a unified service to manage scaling for multiple resources including EC2, DynamoDB, Amazon Aurora, and ECS.

EC2 Auto Scaling điều chỉnh số lượng instance trong nhóm EC2. AWS Auto Scaling cho phép cấu hình mở rộng từ một giao diện chung cho EC2, DynamoDB, Aurora và ECS.
</details>

---

**74. What is the primary difference between Amazon CloudWatch and AWS CloudTrail?**

**A.** CloudWatch is used exclusively for billing alerts, while CloudTrail manages automated scaling events.

**B.** CloudWatch monitors resource performance metrics and logs, while CloudTrail records AWS API calls and user activity across the account.

**C.** CloudWatch tracks user api activity, while CloudTrail monitors application performance.

**D.** CloudWatch operates at the network routing layer, while CloudTrail manages physical server hardware.

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** CloudWatch monitors resource performance metrics and logs, while CloudTrail records AWS API calls and user activity across the account.

Ví dụ, CloudWatch cho biết CPU của EC2 đang ở mức nào, còn CloudTrail cho biết ai đã gọi API để dừng instance và vào lúc nào.
</details>

---

**75. Which AWS service monitors your AWS resources and applications in real time, collecting metrics, logs, and events to provide actionable operational insights?**

**A.** AWS CloudTrail

**B.** Amazon CloudWatch

**C.** Amazon Inspector

**D.** AWS Config

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** Amazon CloudWatch

CloudWatch thu thập chỉ số, log và sự kiện để theo dõi hiệu năng và tình trạng hoạt động của tài nguyên AWS và ứng dụng.
</details>

---

**76. A DevOps engineer needs to aggregate and search through application error logs generated by code running inside Amazon EC2 instances. Which CloudWatch feature should they use?**

**A.** CloudWatch Synthetics

**B.** CloudWatch Evident

**C.** CloudWatch Logs

**D.** CloudWatch Metrics

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** CloudWatch Logs

CloudWatch Agent có thể gửi log ứng dụng từ các EC2 instance về CloudWatch Logs để tìm kiếm và lọc lỗi tập trung.
</details>

---

**77. What is the purpose of the "Cool-down period" in an Amazon EC2 Auto Scaling group?**

**A.** It pauses incoming web traffic at the load balancer level during an active deployment.

**B.** It prevents the Auto Scaling group from launching or terminating additional instances before the previous scaling activity takes effect.

**C.** It allows the physical host hardware to lower its core temperature.

**D.** It shuts down all instances during non-business hours to minimize account costs.

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** It prevents the Auto Scaling group from launching or terminating additional instances before the previous scaling activity takes effect.

Với chính sách simple scaling, nhóm Auto Scaling chờ hết thời gian cooldown để thay đổi trước đó có thời gian phát huy tác dụng rồi mới thực hiện lần điều chỉnh tiếp theo.
</details>

---

**78. In Amazon CloudWatch, what term describes a time-ordered set of data points published to the service that represents a specific performance variable (such as CPUUtilization or NetworkIn)?**

**A.** Log Stream

**B.** Metric

**C.** Namespace

**D.** Dimension

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** Metric

Một metric là chuỗi giá trị theo thời gian của một chỉ số, ví dụ mức sử dụng CPU (CPUUtilization).
</details>

---

**79. A retail company expects a massive surge in website traffic every Friday at 12:00 PM due to a recurring flash sale. Which type of Auto Scaling configuration is best suited to handle this predictable traffic pattern?**

**A.** Dynamic Target Tracking Scaling

**B.** Step Scaling based on memory utilization

**C.** Scheduled Scaling

**D.** Predictive Scaling using Machine Learning

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Scheduled Scaling

Vì đợt sale diễn ra đúng 12 giờ trưa mỗi thứ Sáu, bạn có thể đặt lịch tăng số lượng instance trước giờ đó để đón lượng truy cập tăng.
</details>

---

**80. A developer needs to modify an existing Amazon EC2 instance's attribute via the AWS CLI to change its instance type from t3.micro to t3.small. What state must the instance be in before executing this command?**

**A.** Terminated

**B.** Pending

**C.** Stopped

**D.** Running

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Stopped

EC2 instance phải ở trạng thái stopped trước khi chạy modify-instance-attribute để đổi loại instance từ t3.micro sang t3.small.
</details>

---

**81. Which command allows you to view the real-time configuration details, CIDR blocks, and state of all your current VPCs via the AWS CLI?**

**A.** `aws vpc show-all`

**B.** `aws ec2 list-vpcs`

**C.** `aws ec2 view-vpcs`

**D.** `aws ec2 describe-vpcs`

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** `aws ec2 describe-vpcs`

Lệnh trả về thông tin các VPC trong Region đang được truy vấn, gồm VPC ID, khối CIDR và trạng thái.
</details>

---

**82. What is the primary functional difference between the `aws iam put-user-policy` and `aws iam attach-user-policy` commands in the AWS CLI?**

**A.** `put-user-policy` uploads a local CSV credential file, while `attach-user-policy` activates multi-factor authentication.

**B.** `put-user-policy` modifies permission boundaries, while `attach-user-policy` changes the user's primary login password.

**C.** `put-user-policy` creates an inline policy embedded directly inside the specific user, while `attach-user-policy` links a managed policy using its ARN.

**D.** `put-user-policy` creates an AWS-managed policy, while `attach-user-policy` creates a customer-managed policy.

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** put-user-policy creates an inline policy embedded directly inside the specific user, while attach-user-policy links a managed policy using its ARN.

put-user-policy tạo hoặc cập nhật policy gắn trực tiếp vào một IAM user. attach-user-policy gắn một managed policy có sẵn bằng ARN.
</details>

---

**83. An administrator wants to attach an AWS-managed policy to an IAM user using the AWS CLI. Which command should they use?**

**A.** `aws iam attach-user-policy`

**B.** `aws iam connect-user-policy`

**C.** `aws iam put-user-policy`

**D.** `aws iam add-user-policy`

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** `aws iam attach-user-policy`

Dùng `--user-name` để chỉ định IAM user và `--policy-arn` để chỉ định policy do AWS quản lý.
</details>

---

**84. Which AWS CLI command is used to provision a new, empty Amazon Elastic File System (Amazon EFS) with a regional performance mode?**

**A.** `aws storage create-efs-file-system`

**B.** `aws efs create-file-system --performance-mode regional`

**C.** `aws efs create-file-system --creation-token token-123`

**D.** `aws ec2 create-efs --creation-token token-123`

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** `aws efs create-file-system --creation-token token-123`

EFS mặc định tạo hệ thống tệp loại Regional khi bỏ qua `--availability-zone-name`. Chế độ hiệu năng mặc định là `generalPurpose`.
</details>

---

**85. When using the AWS CLI to deploy a public subnet, which command must be run to ensure EC2 instances launched inside it automatically receive a public IPv4 address?**

**A.** `aws ec2 modify-subnet-attribute --subnet-id subnet-12345678 --map-public-ip-on-launch`

**B.** `aws ec2 update-subnet-attribute --subnet-id subnet-12345678 --public-ip true`

**C.** `aws ec2 change-subnet-metadata --subnet-id subnet-12345678 --auto-assign-ip`

**D.** `aws ec2 set-public-ip --subnet-id subnet-12345678 --enable`

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** `aws ec2 modify-subnet-attribute --subnet-id subnet-12345678 --map-public-ip-on-launch`

Cờ `--map-public-ip-on-launch` bật tính năng tự động gán IPv4 công khai cho các EC2 instance mới khởi chạy trong subnet.
</details>

---

**86. An administrator wants to create a 100 GB General Purpose SSD (`gp3`) Amazon EBS volume in the `us-east-1a` availability zone using the AWS CLI. Which command should they execute?**

**A.** `aws ebs create-volume --type gp3 --gb 100 --az us-east-1a`

**B.** `aws storage create-ebs --volume-type gp3 --size 100 --availability-zone us-east-1a`

**C.** `aws ec2 create-volume --volume-type gp3 --size 100 --availability-zone us-east-1a`

**D.** `aws ec2 make-volume --size 100 --volume-type gp3 --zone us-east-1a`

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** `aws ec2 create-volume --volume-type gp3 --size 100 --availability-zone us-east-1a`

Lệnh tạo EBS volume loại `gp3` trong `us-east-1a`. Tham số `--size 100` được tính theo GiB.
</details>

---

**87. Which AWS CLI command allows you to view the metadata and configuration details of an existing IAM role named `LambdaExecutionRole`?**

**A.** `aws iam view-role --role-name LambdaExecutionRole`

**B.** `aws iam show-role --role-name LambdaExecutionRole`

**C.** `aws iam list-role --role-name LambdaExecutionRole`

**D.** `aws iam get-role --role-name LambdaExecutionRole`

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** `aws iam get-role --role-name LambdaExecutionRole`

Lệnh trả về thông tin của IAM role, gồm ARN và trust policy quy định ai được phép đảm nhận role.
</details>

---

**88. Which AWS CLI high-level s3 command efficiently copies a local directory of documents to an S3 bucket while ensuring that only new or modified files are uploaded?**

**A.** `aws s3 sync ./documents s3://my-bucket/documents`

**B.** `aws s3 copy-dir ./documents s3://my-bucket/documents`

**C.** `aws s3 upload ./documents s3://my-bucket/documents --update`

**D.** `aws s3 cp ./documents s3://my-bucket/documents --all`

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** `aws s3 sync ./documents s3://my-bucket/documents`

`sync` tải lên tệp chưa có trên S3, tệp có kích thước khác bản trên S3 hoặc tệp có thời điểm sửa đổi mới hơn.
</details>

---

**89. Which AWS CLI command is used to launch one or more Amazon EC2 instances with a specific AMI, instance type, and key pair?**

**A.** `aws ec2 launch-instances --image-id ami-12345678 --type t3.micro --key-pair MyKeyPair`

**B.** `aws ec2 create-instances --ami ami-12345678 --instance-type t3.micro --key MyKeyPair`

**C.** `aws ec2 start-instances --image-id ami-12345678 --instance-type t3.micro --key-name MyKeyPair`

**D.** `aws ec2 run-instances --image-id ami-12345678 --instance-type t3.micro --key-name MyKeyPair --count 1`

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** `aws ec2 run-instances --image-id ami-12345678 --instance-type t3.micro --key-name MyKeyPair --count 1`

`run-instances` tạo và khởi chạy EC2 instance mới với AMI, loại máy và cặp khóa đã chỉ định. `--count 1` yêu cầu tạo một instance.
</details>

---

**90. Which AWS CLI command is used to create a new, empty Amazon S3 bucket named `my-company-backup-bucket-2026`?**

**A.** `aws s3 mb s3://my-company-backup-bucket-2026`

**B.** `aws s3 create-bucket --bucket my-company-backup-bucket-2026`

**C.** `aws s3 make-bucket --bucket my-company-backup-bucket-2026`

**D.** `aws s3api new-bucket --name my-company-backup-bucket-2026`

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** `aws s3 mb s3://my-company-backup-bucket-2026`

`mb` là lệnh tạo bucket của nhóm lệnh `aws s3`. Tên bucket được truyền dưới dạng `s3://tên-bucket`.
</details>

---

**91. After creating an Internet Gateway via `aws ec2 create-internet-gateway`, what is the required next step in the AWS CLI to link it to your target VPC?**

**A.** `aws ec2 link-internet-gateway --id igw-12345678 --target vpc-12345678`

**B.** `aws ec2 attach-internet-gateway --internet-gateway-id igw-12345678 --vpc-id vpc-12345678`

**C.** `aws ec2 connect-gateway --gateway-id igw-12345678 --vpc-id vpc-12345678`

**D.** `aws vpc associate-gateway --internet-gateway-id igw-12345678 --vpc-id vpc-12345678`

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** `aws ec2 attach-internet-gateway --internet-gateway-id igw-12345678 --vpc-id vpc-12345678`

Lệnh gắn Internet Gateway vừa tạo vào VPC được chỉ định bằng `--vpc-id`.
</details>

---

**92. When creating an IAM access key via the AWS CLI using `aws iam create-access-key`, where is the Secret Access Key displayed?**

**A.** It is securely saved into a hidden local file named `~/.aws/secret.txt`.

**B.** It can be retrieved at any later date by running the `aws iam get-access-key` command.

**C.** It is output exactly once in the command's JSON response and cannot be retrieved via the API/CLI again.

**D.** It is automatically emailed to the AWS account root user's registered address.

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** It is output exactly once in the command's JSON response and cannot be retrieved via the API/CLI again.

Trong kết quả JSON, khóa nằm ở trường AccessKey.SecretAccessKey. Các lệnh API hoặc CLI sau đó không thể truy xuất lại khóa bí mật này.
</details>

---

**93. Which AWS CLI command is used to provision a new Amazon VPC with a specific IPv4 CIDR block?**

**A.** `aws ec2 init-vpc --cidr-block 10.0.0.0/16`

**B.** `aws ec2 create-vpc --cidr-block 10.0.0.0/16`

**C.** `aws vpc provision --cidr 10.0.0.0/16`

**D.** `aws ec2 make-vpc --cidr-block 10.0.0.0/16`

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** `aws ec2 create-vpc --cidr-block 10.0.0.0/16`

Tham số `--cidr-block` chỉ định dải địa chỉ IPv4 cho VPC mới.
</details>

---

**94. Which AWS CLI command is used to permanently delete an Amazon EC2 instance and automatically purge its ephemeral root storage volumes?**

**A.** `aws ec2 delete-instances --instance-ids i-1234567890abcdef0`

**B.** `aws ec2 stop-instances --instance-ids i-1234567890abcdef0 --force`

**C.** `aws ec2 remove-instances --instance-ids i-1234567890abcdef0`

**D.** `aws ec2 terminate-instances --instance-ids i-1234567890abcdef0`

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** `aws ec2 terminate-instances --instance-ids i-1234567890abcdef0`

Lệnh chấm dứt instance vĩnh viễn và xóa dữ liệu trên Instance Store. Với ổ EBS, việc tự động xóa phụ thuộc vào `DeleteOnTermination=true`.
</details>

---

**95. When configuring an Amazon DynamoDB table, which type of primary key must be unique on its own and consists of a single attribute?**

**A.** Sort key (Range key)

**B.** Partition key (Hash key)

**C.** Composite primary key

**D.** Global secondary index

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** Partition key (Hash key)

Khi khóa chính chỉ gồm một thuộc tính, giá trị của partition key phải duy nhất cho mỗi item. Nếu dùng khóa chính ghép, cặp partition key + sort key mới là giá trị phải duy nhất.
</details>

---

**96. Which of the following best describes the core data model and architecture of Amazon DynamoDB?**

**A.** A hierarchical graph database optimized for tracking social network connections.

**B.** A serverless, fully managed NoSQL key-value and document database that delivers single-digit millisecond performance at any scale.

**C.** A column-oriented data warehouse designed exclusively for massive analytical reporting.

**D.** A relational database engine optimized for complex SQL joins across thousands of tables.

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** A serverless, fully managed NoSQL key-value and document database that delivers single-digit millisecond performance at any scale.

DynamoDB là dịch vụ serverless do AWS quản lý, được thiết kế để duy trì độ trễ dưới 10 ms khi tải tăng.
</details>

---

**97. What is the primary operational benefit of using Amazon DynamoDB's On-Demand capacity mode instead of Provisioned capacity mode?**

**A.** It restricts data access strictly to standard business hours.

**B.** It converts NoSQL data models back into relational SQL structures automatically.

**C.** It requires you to accurately forecast and pre-allocate your Read and Write Capacity Units (RCUs/WCUs).

**D.** It automatically accommodates workloads that are unpredictable or spike instantly, billing you strictly on a per-request basis.

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** It automatically accommodates workloads that are unpredictable or spike instantly, billing you strictly on a per-request basis.

On-Demand phù hợp với tải khó dự đoán vì DynamoDB tự điều chỉnh công suất và tính phí đọc/ghi theo yêu cầu thực tế. Khả năng đáp ứng tức thời phụ thuộc vào mức tải đỉnh trước đó.
</details>

---

**98. How does Amazon Redshift achieve significant storage compression and rapid query performance for analytical aggregations over millions of rows?**

**A.** By restricting all data tables to a maximum size of 10 gigabytes.

**B.** By utilizing standard physical magnetic tapes inside isolated underground facilities.

**C.** By disabling all forms of data encryption and security scanning.

**D.** By storing data in a columnar format rather than a traditional row-by-row structure.

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** By storing data in a columnar format rather than a traditional row-by-row structure.

Redshift nén dữ liệu theo từng cột và chỉ đọc các cột mà truy vấn cần, giúp giảm lượng dữ liệu phải đọc khi tổng hợp hàng triệu dòng.
</details>

---

**99. What type of database solution is Amazon Redshift?**

**A.** A serverless key-value NoSQL database for real-time mobile app state tracking.

**B.** An in-memory cache system designed to sit in front of an existing relational database.

**C.** A fully managed, petabyte-scale data warehouse that uses columnar storage and mass parallel processing (MPP) for complex analytical queries.

**D.** A graph database engine built specifically for analyzing highly connected fraud-detection datasets.

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** A fully managed, petabyte-scale data warehouse that uses columnar storage and mass parallel processing (MPP) for complex analytical queries.

Redshift kết hợp lưu trữ theo cột với xử lý song song hàng loạt (MPP) để thực hiện các truy vấn phân tích phức tạp trên dữ liệu lớn.
</details>

---

**100. What is the principle of least privilege in IAM?**

**A.** Giving users only the permissions they need to perform their tasks

**B.** Assigning permissions to all users equally

**C.** Granting users full administrative rights for efficiency

**D.** Allowing unrestricted access to simplify management

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Giving users only the permissions they need to perform their tasks

Nguyên tắc đặc quyền tối thiểu chỉ cấp đúng quyền cần thiết. Ví dụ, người dùng chỉ cần đọc tệp trong một bucket S3 thì chỉ được cấp quyền đọc tệp trong bucket đó.
</details>

---

**101. After creating a new IAM user, how can you assign permissions in the AWS Management Console?**

**A.** Modify the user's VPC route table

**B.** Create an EC2 key pair for the user

**C.** Enable CloudTrail logging for the user

**D.** Attach an IAM policy directly to the user

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Attach an IAM policy directly to the user

Trong IAM Console, chọn user rồi vào Permissions → Add permissions → Attach policies directly để gắn policy.
</details>

---

**102. You need to launch a new EC2 instance using the AWS CLI. Which command would you use?**

**A.** `aws ec2 create-instance`

**B.** `aws ec2 run-instance`

**C.** `aws ec2 start-instances`

**D.** `aws ec2 run-instances`

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** `aws ec2 run-instances`

Lệnh này tạo và khởi chạy một hoặc nhiều EC2 instance mới.
</details>

---

**103. What does the “pay-as-you-go” pricing model in cloud computing mean?**

**A.** You pay for all services upfront

**B.** You pay based on the size of your data center

**C.** You pay only for what you use

**D.** You pay a flat fee each month

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** You pay only for what you use

Chi phí dựa trên mức sử dụng thực tế, ví dụ thời gian chạy của một EC2 instance On-Demand.
</details>

---

**104. Which IAM feature allows you to group multiple users and manage permissions collectively?**

**A.** IAM User

**B.** IAM Role

**C.** IAM Group

**D.** IAM Policy

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** IAM Group

Gắn policy vào nhóm để cấp cùng một bộ quyền cho các IAM user là thành viên của nhóm.
</details>

---

**105. What is the function of AWS Security Groups?**

**A.** Provide DDoS protection

**B.** Encrypt data at rest

**C.** Enable multi-factor authentication (MFA)

**D.** Act as a firewall for controlling inbound and outbound traffic

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** Act as a firewall for controlling inbound and outbound traffic

Security Group dùng các quy tắc để kiểm soát lưu lượng mạng đi vào và đi ra khỏi EC2 instance.
</details>

---

**106. Which module covers Amazon Route 53 and Amazon CloudFront?**

**A.** Module 5: Networking and Content Delivery

**B.** Module 4: AWS Cloud Security

**C.** Module 7: Storage

**D.** Module 10: Automatic Scaling and Monitoring

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Module 5: Networking and Content Delivery

Mô-đun này giới thiệu Route 53 cho DNS và CloudFront cho phân phối nội dung.
</details>

---

**107. What should you do to enhance the security of an IAM user account?**

**A.** Enable multi-factor authentication (MFA)

**B.** Use long-term access keys for all users

**C.** Share credentials with team members

**D.** Disable multi-factor authentication (MFA)

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Enable multi-factor authentication (MFA)

MFA yêu cầu thêm một yếu tố xác thực ngoài mật khẩu, giúp bảo vệ tài khoản IAM khi mật khẩu bị lộ.
</details>

---

**108. The AWS Shared Responsibility Model is primarily covered in which module?**

**A.** Module 6: Compute

**B.** Module 3: AWS Global Infrastructure

**C.** Module 4: AWS Cloud Security

**D.** Module 8: Databases

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Module 4: AWS Cloud Security

Mô-đun này trình bày cách phân chia trách nhiệm bảo mật giữa AWS và khách hàng.
</details>

---

**109. How many availability zones are present in a typical AWS region?**

**A.** 5-7

**B.** 3 or more

**C.** 1-2

**D.** 2-3

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** 3 or more

Một AWS Region điển hình có ít nhất 3 Availability Zone, giúp triển khai ứng dụng có tính sẵn sàng cao.
</details>

---

**110. What is the primary benefit of cloud computing?**

**A.** Increased control over servers

**B.** Reduced physical hardware

**C.** High upfront capital costs

**D.** Unlimited storage capacity

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** Reduced physical hardware

Dùng tài nguyên đám mây giúp doanh nghiệp giảm số máy chủ và thiết bị vật lý phải tự mua, vận hành và bảo trì.
</details>

---

**111. You want to allow inbound SSH (port 22) access to your EC2 instance from a specific IP address. Where can you configure this in the AWS Console?**

**A.** EC2 → Instances → Security → Edit inbound rules

**B.** VPC → Route Tables → Add route

**C.** S3 → Bucket Policies → Edit JSON

**D.** IAM → Users → Permissions tab

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** EC2 → Instances → Security → Edit inbound rules

Trong tab Security của instance, mở Security Group đang gắn rồi chọn Edit inbound rules. Thêm quy tắc SSH (TCP 22) với địa chỉ IPv4 nguồn ở dạng IP/32 để chỉ cho phép đúng một địa chỉ.
</details>

---

**112. You want to create a new S3 bucket called `my-data-bucket` in the `us-east-1` region using the AWS CLI. Which command is correct?**

**A.** `aws s3 make-bucket --bucket my-data-bucket --region us-east-1`

**B.** `aws s3 create-bucket --bucket my-data-bucket --region us-east-1`

**C.** `aws s3api create-bucket --bucket my-data-bucket --create-region us-east-1`

**D.** `aws s3api create-bucket --bucket my-data-bucket --region us-east-1`

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** `aws s3api create-bucket --bucket my-data-bucket --region us-east-1`

Khi tạo bucket ở `us-east-1`, có thể bỏ qua `LocationConstraint`.
</details>

---

**113. In the AWS Management Console, you want to attach an IAM role to an existing EC2 instance. Where should you navigate?**

**A.** EC2 → Volumes → Modify IAM role

**B.** IAM → Users → Attach role

**C.** IAM → Roles → Create role

**D.** EC2 → Instances → Select instance → Actions → Security → Modify IAM role

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** EC2 → Instances → Select instance → Actions → Security → Modify IAM role

Chọn IAM role cần gắn, rồi nhấn Update IAM role.
</details>

---

**114. Which of the following provides DDoS protection?**

**A.** AWS Lambda

**B.** AWS Shield

**C.** AWS EC2

**D.** AWS CloudTrail

<details><summary><strong>Answer and Explanation</strong></summary>

**B.** AWS Shield

AWS Shield bảo vệ tài nguyên AWS trước các cuộc tấn công từ chối dịch vụ phân tán (DDoS).
</details>

---

**115. In the AWS Console, where would you go to enable MFA (Multi-Factor Authentication) for a specific IAM user?**

**A.** IAM → Users → Select user → Security credentials → Assign MFA device

**B.** IAM → Access Analyzer → Create analyzer

**C.** IAM → Policies → Edit JSON

**D.** IAM → Roles → Select role → Security credentials

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** IAM → Users → Select user → Security credentials → Assign MFA device

Trong tab Security credentials của user, mục Multi-factor authentication (MFA) cho phép đăng ký thiết bị xác thực.
</details>

---

**116. How does AWS help ensure high availability for its services?**

**A.** Multi-Availability Zone deployment

**B.** Flat-rate pricing

**C.** Single data center strategy

**D.** Pay-per-use pricing

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** Multi-Availability Zone deployment

Triển khai trên nhiều AZ giúp dịch vụ tiếp tục hoạt động ở AZ khác nếu một AZ gặp sự cố.
</details>

---

**117. What is Amazon Elastic Block Store (EBS) primarily used for?**

**A.** File storage

**B.** Object storage

**C.** Block storage

**D.** Data transfer

<details><summary><strong>Answer and Explanation</strong></summary>

**C.** Block storage

Amazon EBS cung cấp ổ đĩa lưu trữ dạng khối cho EC2, dùng làm ổ khởi động hoặc ổ dữ liệu.
</details>

---

**118. Which AWS certification exam does the course help prepare for?**

**A.** AWS Certified Cloud Practitioner

**B.** AWS Certified Developer – Associate

**C.** AWS Certified Solutions Architect – Associate

**D.** AWS Certified SysOps Administrator – Associate

<details><summary><strong>Answer and Explanation</strong></summary>

**A.** AWS Certified Cloud Practitioner

Khóa AWS Academy Cloud Foundations giúp ôn các kiến thức nền tảng về dịch vụ, bảo mật và chi phí AWS cho kỳ thi này.
</details>

---

**119. You want to list all S3 buckets in your AWS account using the AWS CLI. Which command should you use?**

**A.** `aws ec2 describe-instances`

**B.** `aws s3 list-buckets`

**C.** `aws s3api create-bucket`

**D.** `aws s3 ls`

<details><summary><strong>Answer and Explanation</strong></summary>

**D.** `aws s3 ls`

Khi chạy không kèm tên bucket, lệnh liệt kê các bucket S3 trong tài khoản đang dùng.
</details>

---
