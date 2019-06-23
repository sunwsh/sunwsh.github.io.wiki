linux netfilter

支持的hook类型
enum nf_inet_hooks {
	NF_INET_PRE_ROUTING,
	NF_INET_LOCAL_IN,
	NF_INET_FORWARD,
	NF_INET_LOCAL_OUT,
	NF_INET_POST_ROUTING,
	NF_INET_NUMHOOKS
};

![](https://img-blog.csdn.net/20140222152536312?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvc3VpeXVhbjE5ODQwMjA4/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

注册 hook的函数：nf_register_net_hooks


![](https://img-blog.csdn.net/20140224194526328?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvc3VpeXVhbjE5ODQwMjA4/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)


