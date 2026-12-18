## Streamlit
使用```streamlit run xxx.py```运行对应的python前端代码
[https://docs.streamlit.io/develop/api-reference](url)可以查看对应可以使用的组件
前端页面：
```
import streamlit as st
import time

from streamlit import session_state

import ollama_utils

st.title("Chat bot test")

if "messages" not in st.session_state:
    st.session_state["messages"] = []
    st.session_state["messages"].append({'role': 'assistant', 'content': "What can i help you?"})

# history data
# st.chat_message("assistant").write('What can i help you?')
for message in st.session_state["messages"]:
    st.chat_message(message['role']).write(message['content'])


prompt = st.chat_input("Say something")

if prompt is not None:

    st.chat_message("user").write(prompt)
    st.session_state["messages"].append({'role': 'user', 'content': prompt})
    messages = [
        {'role': 'user', 'content': prompt},
    ]
    with st.spinner("Thinking..."):
        result = ollama_utils.get_ollama_chat_result(st.session_state["messages"][-20:])
        print(st.session_state["messages"][-20:])
    st.chat_message("assistant").write(result)
    st.session_state["messages"].append({'role': 'assistant', 'content': result})


```
## Ollama
使用ollama进行本地模型调用 本地部署qwen2.5:3b模型
前端调用```get_ollama_chat_result```方法
```
import ollama
client = ollama.Client("http://127.0.0.1:11434/")


def get_ollama_chat_result(messages):
    result = client.chat(
        model="qwen2.5:3b",
        messages=messages
    )
    return result.message.content

if __name__ == '__main__':
    messages = [
        {'role': 'user', 'content': '你是谁'},
    ]
    data = get_ollama_chat_result(messages)
    print(data)
```


包含了单次历史消息保存，每次对话将最近20条消息发送给本地ollama模型

效果如下：

<img width="751" height="583" alt="Screenshot 2026-12-17 at 10 05 24 PM" src="https://github.com/user-attachments/assets/8516feee-2d7c-4a09-9e77-eadf2fba2a71" />