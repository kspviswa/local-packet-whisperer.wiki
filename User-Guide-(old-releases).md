> **Note:** This user guide is based on initial releases of LPW. Some screens might have changed but the flow still largely remains the same

## Installation

1) Install *LPW* using pip
```
pip install lpw
```

2) This will install `lpw` CLI in your machine. Now simply Start or Stop LPW as follows:

```
lpw {start or stop}
lpw -h #for help
```
## Usage

3) LPW will automatically fetch the local models from Ollama local repo and populate the dropdown. Select a model to start your test. You can play with more than 1 model to compare the results 😎

![](https://github.com/kspviswa/local-packet-whisperer/blob/main/gifs/select_models.gif)

4) Now upload a PCAP/PCAPNG file.

![](https://github.com/kspviswa/local-packet-whisperer/blob/main/gifs/upload_pcap.gif)

5) You can now start to chat with LPW and ask questions about the packet. **Please Note: The performance of LPW depends on the underlying model. So feel free to download as many local LLMs from Ollama and try it.** It is fun to see different response 🤩🤩🤩.

![](https://github.com/kspviswa/local-packet-whisperer/blob/main/gifs/packet_chat.gif)
*(This is a long gif. You will find LLM response at the end of the gif)*

6) By default *PyShark* parse the pcap till transport layer. If you want, you can help the LLM to parse application layer by selecting protocol filter in the analysis *(just like how we would do in wireshark)* .

![](https://github.com/kspviswa/local-packet-whisperer/blob/main/gifs/chat_with_ntp.gif)

