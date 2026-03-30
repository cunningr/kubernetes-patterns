# HttpFleet

This helm chart will deploy a fleet of web containers that provide various endpoints useful for testing things like Load Balancing, Gateway API, source IP preservation, DSR, L7 Network Policy etc.  The high-level functionality provided is as follows:

**What is my source IP?**

Do a `GET` request to `http://<lb-ip>` to get determine what the workload sees as your IP address.  Note that this is the actual network level IP address seen by the server and is useful to test DSR and source IP preservation.

**Which endpoint am I talking to?**

Do a `GET` request to `http://<lb-ip>/host` or `http://<lb-ip>/host.json` to get response similar to the below:

```
{
  "host": "k8s-02/v1-httpfleet-579b7c8788-pvvpf",
  "your_ip": "10.100.19.85"
}
```

Note: `k8s-02` represents the hosting cluster and is a setting in the helm chart values `cluster`.  This is useful for testing load sharing, and cluster-mesh service settings for example.  You creat two deployments of the chart (e.g. v1 and v2) and use Gateway API to demonstrate Green/Blue deployments for example.  There is an example python script in the nodes below that will giv you a nice output of the percentage load balancing.

```
helm upgrade -i v1 . --set cluster='k8s-01' --set service.type='ClusterIP'
helm upgrade -i v2 . --set cluster='k8s-01' --set service.type='ClusterIP'
```

Note2:  According to the docs, we cannot configure DSR with VXLAN encap: https://docs.isovalent.com/configuration-guide/networking/kpr/advanced/configure-dsr-mode.html#


**What HTTP headers do we send?**

Gateway API and ILB can be used to insert or manipulate HTTP headers.  You can use the `http://<lb-ip>/headers` or `http://<lb-ip>/headers.json` to see which headers were recieved.

**L7 Network Policy**

The `http://<lb-ip>/danger` endpoint can be treated as a sensitive API endpoint. Use network policy to restrict access for North-South, East-West traffic.

**Custom request/responses**

We also include the popular [echoserver](https://ealenn.github.io/Echo-Server/pages/quick-start/kubernetes.html) in the deployment which can be used to create custom responses.  Check the docs above for detailed usage.

`curl http://<lb-ip>:8080`

## Extras

Here is a python script that will poll the VIP and record the backend hit in a table:

```
import time
import argparse
import requests
from urllib3.exceptions import InsecureRequestWarning
import json
import os
from collections import Counter
import warnings

FIELD = 'host'
POLL_INTERVAL = 0.1                   # seconds
PRINT_INTERVAL = 2.0                  # seconds

def parse_args():
    parser = argparse.ArgumentParser(
        description="HTTP/HTTPS polling client"
    )

    parser.add_argument(
        "-u", "--url",
        required=True,
        help="Target URL (http or https)"
    )

    parser.add_argument(
        "-k", "--insecure",
        action="store_true",
        help="Disable TLS certificate verification"
    )

    return parser.parse_args()

def clear_console():
    os.system('cls' if os.name == 'nt' else 'clear')

def print_table(counter, total):
    clear_console()
    print(f"Total requests: {total}")
    print("-" * 40)
    print(f"{FIELD:20} | {'Count':>6} | {'Percent':>7}")
    print("-" * 40)
    for host, count in counter.items():
        pct = (count / total) * 100 if total > 0 else 0
        print(f"{host:20} | {count:6d} | {pct:6.2f}%")
    print("-" * 40)

def main():
    args = parse_args()
    # Suppress warnings ONLY when insecure mode used
    if args.insecure:
        warnings.simplefilter("ignore", InsecureRequestWarning)

    verify = not args.insecure
    url = args.url

    counts = Counter()
    total_requests = 0
    last_print = time.time()

    while True:
        try:
            r = requests.get(url, verify=verify, timeout=1)
            data = r.json()

            # extract host
            host = data.get(FIELD)
            if host is not None:
                counts[host] += 1
                total_requests += 1

        except Exception as e:
            # network or JSON errors shouldn't kill the loop
            print(f"Error: {e}")

        # print every 2 seconds
        if time.time() - last_print >= PRINT_INTERVAL:
            print_table(counts, total_requests)
            last_print = time.time()

        # wait 0.1 seconds
        time.sleep(POLL_INTERVAL)

if __name__ == "__main__":
    main()
```