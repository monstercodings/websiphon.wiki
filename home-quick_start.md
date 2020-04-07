### 快速开始

> 使用默认爬取流程，可以非常快速的开发一个定制爬虫，并且符合大部分需求场景，单文件爬虫即可稳定高效的执行持续爬取任务

```java
import lombok.extern.slf4j.Slf4j;
import org.jsoup.Jsoup;
import org.junit.jupiter.api.Test;
import top.codings.websiphon.bean.WebRequest;
import top.codings.websiphon.core.Crawler;
import top.codings.websiphon.core.context.CrawlerContext;
import top.codings.websiphon.core.processor.WebProcessorAdapter;
import top.codings.websiphon.core.support.CrawlerBuilder;
import top.codings.websiphon.exception.WebParseException;

@Slf4j
public class SpiderDemo {
    @Test
    public void test() throws InterruptedException {
        // 构建爬虫对象
        Crawler crawler = CrawlerBuilder.create()
                // 配置文档处理器，用于解析返回的html并抽取你想要的信息
                .addLast(new WebProcessorAdapter<WebRequest>() {
                    @Override
                    public void process(WebRequest request, CrawlerContext context) throws WebParseException {
                        if (!request.getResponse().getContentType().startsWith("text")) {
                            return;
                        }
                        log.debug("收到响应 -> {} | {}", Jsoup.parse(request.getResponse().getHtml()).title(), request.getUrl());
                        // 显式调用该方法才会将处理事件传递到下一个处理器中继续处理
                        fireProcess(request, context);
                    }
                })
                // 设置网络请求最大并发数
                .setNetworkThread(5)
                // 设置最大处理线程数
                .setParseThread(10)
                .build();
        // 设置爬虫的名字(必须)
        crawler.getContext().setId("测试爬虫");
        // 启动爬虫(异步)
        crawler.start();
        // 构建爬取任务
        WebRequest request = new WebRequest();
        // 设置需要爬取的入口URL
        request.setUrl("https://www.163.com/");
        // 使用扩散插件的情况下，最大的扩散深度
        request.setMaxDepth(1);
        // 设置超时
        request.setTimeout(6000);
        // 将任务推送给爬虫(异步)
        crawler.push(request);
        // 由于是使用test进行测试，此处必须阻塞主线程
        // 使用main函数或配合spring开发时无需做任何线程阻塞的动作，Websiphon会持续运行
        Thread.currentThread().join();
    }
}
```