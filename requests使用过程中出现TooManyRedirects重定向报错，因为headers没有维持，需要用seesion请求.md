`python
    # 使用requests的注意带点：

    # 报错：直接使用requests.get()报错啦，requests.exceptions.TooManyRedirects: Exceeded 30 redirects.
    #     [错误代码]beijing_metro = requests.get('https://baike.baidu.com/item/%E5%8C%97%E4%BA%AC%E5%9C%B0%E9%93%81/408485')
    # 因为重定向，而导致headers没有维持，后面通过session去get请求


    # 正常的代码
    user_agent = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/74.0.3729.131 Safari/537.36'
    headers = {'User-Agent': user_agent}
    sessions = requests.session()
    sessions.headers = headers
    beijing_metro = sessions.get('https://baike.baidu.com/item/%E5%8C%97%E4%BA%AC%E5%9C%B0%E9%93%81/408485')
    print(beijing_metro)

    【参考】https://www.jianshu.com/p/bcf8bf2b3152
`