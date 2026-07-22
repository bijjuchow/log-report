An Apache-style access log is at /app/access.log. Read it, analyze the traffic, and write a JSON summary report to /app/report.json.

The report must be a single JSON object with exactly these three keys:

- total_requests (integer): the total number of request lines in the log.
- unique_ips (integer): the number of distinct client IP addresses. The client IP is the first whitespace-separated field on each line.
- top_path (string): the request path that appears most often. Each line contains a quoted request such as "GET /index.html HTTP/1.1"; the path is the second token inside those quotes.

Success criteria:

1. A file exists at /app/report.json and contains a single JSON object with the keys total_requests, unique_ips, and top_path.
2. total_requests equals the number of request lines in the log.
3. unique_ips equals the number of distinct client IP addresses in the log.
4. top_path equals the path requested most frequently in the log.
