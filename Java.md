## Usage Examples

Feel free to copy/paste.

```java
import org.apache.http.Header;
import org.apache.http.client.methods.CloseableHttpResponse;
import org.apache.http.client.methods.HttpPost;
import org.apache.http.entity.AbstractHttpEntity;
import org.apache.http.entity.ByteArrayEntity;
import org.apache.http.impl.client.CloseableHttpClient;
import org.apache.http.impl.client.HttpClients;
import org.apache.http.message.BasicHeader;

import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.BufferOverflowException;
import java.util.Iterator;
import java.util.logging.Logger;
import java.util.zip.GZIPOutputStream;


public class HTTPClientExamples {

    private static final Logger logger = Logger.getLogger("HTTPClientExamples");
    
    private static final Header[] identityEncodingHeaders = new Header[]{
            new BasicHeader("Content-Type", "application/colfer"),
            new BasicHeader("Encoding", "identity"),
            new BasicHeader("Accept", "application/colfer"),
            new BasicHeader("Accept-Encoding", "")
    };

    public CloseableHttpClient httpclient = HttpClients.createDefault();


    public Response call(Request request) throws IOException {
        HttpPost post = new HttpPost("http://example.com/rest");
        post.setHeaders(identityEncodingHeaders);

        byte[] buffer = new byte[2048];

        while (true) {
            try {
                int length = request.marshal(buffer, 0);
                post.setEntity(new ByteArrayEntity(buffer, 0, length));
                break;
            } catch (BufferOverflowException e) {
                logger.info("underestimated request size");
                buffer = new byte[Math.min(Request.colferSizeMax, buffer.length * 4)];
            }
        }

        CloseableHttpResponse result = httpclient.execute(post);
        try {
            long length = result.getEntity().getContentLength();
            if (length > Response.colferSizeMax)
                throw new SecurityException("response exceeds Colfer size limit");

            if (length > buffer.length) {
                logger.info("underestimated response size");
                buffer = new byte[(int) length];
            }
            result.getEntity().getContent().read(buffer);

            Response response = new Response();
            response.unmarshal(buffer, 0, (int) length);
            return response;
        } finally {
            result.close();
        }
    }

    public void exchange(Iterator<Record> feed) throws IOException {
        HttpPost post = new HttpPost("http://example.com/bulk");
        post.setHeader("Accept", "application/colfer");

        Marshaller request = new Marshaller(feed);
        post.setEntity(request);

        CloseableHttpResponse result = httpclient.execute(post);
        try {
            Record.Unmarshaller response = new Record.Unmarshaller(result.getEntity().getContent(), request.buffer);

            while (true) {
                Record record = response.next();
                if (record == null) return;

                // deal with the record...
            }
        } finally {
            result.close();
        }
    }

    private static class Marshaller extends AbstractHttpEntity {

        private final Iterator<Record> source;
        public byte[] buffer;

        public Marshaller(Iterator<Record> source) {
            this.source = source;

            setContentType("application/colfer");
            setContentEncoding("gzip");
        }

        @Override
        public boolean isRepeatable() {
            return false;
        }

        @Override
        public boolean isStreaming() {
            return false;
        }

        @Override
        public long getContentLength() {
            return -1;
        }

        @Override
        public InputStream getContent() throws IOException, UnsupportedOperationException {
            throw new UnsupportedOperationException();
        }

        @Override
        public void writeTo(OutputStream out) throws IOException {
            out = new GZIPOutputStream(out);
            while (source.hasNext())
                buffer = source.next().marshal(out, buffer);
            out.flush();
        }
    }

}
```


## Maven

Fancy developers might want code compilation to be part of the build. The Colfer Maven plugin is [available](https://repo1.maven.org/maven2/net/quies/colfer/colfer-maven-plugin/) from the central repository. It holds compilers for Linux, OSX, OpenBSD and Windows on the AMD64 architecture. No additional software is required. The plugin works well with popular IDEs and Maven's `javadoc:jar` and `source:jar`.

### Configuration Options

#### lang
The target language. The default is `Java`.

#### schemas
The source files. Directories are scanned for files with the colf extension. The default is `src/main/colfer`.

#### formatSchemas
Normalizes schemas on the fly. The default is `false`.

#### packagePrefix
Adds a package prefix. Use slash as a separator when nesting.

#### sizeMax
Sets the default upper limit for serial byte sizes. The expression is applied to the target language under the name ColferSizeMax. The default is `16 * 1024 * 1024`.

#### listMax
Sets the default upper limit for the number of elements in a list. The expression is applied to the target language under the name ColferListMax. The default is `64 * 1024`.

#### superClass
Makes all generated classes extend a super class. Use slash as a package separator. Java only.

#### sourceTarget
Use a specific destination base directory. The default is `"${project.build.directory}/generated-sources/colfer`.


### Complex configuration example

```xml
<plugin>
	<groupId>net.quies.colfer</groupId>
	<artifactId>colfer-maven-plugin</artifactId>
	<version>1.10</version>
	<configuration>
		<sizeMax>2 * 1024</sizeMax>
		<listMax>99</listMax>
		<formatSchema>true</formatSchema>
	</configuration>
	<executions>
	<execution>
		<id>colf-java</id>
		<goals><goal>compile</goal></goals>
		<configuration>
			<packagePrefix>com/example</packagePrefix>
			<superClass>com/example/BeanParent</superClass>
		</configuration>
	</execution>
	<execution>
		<id>colf-ecma</id>
		<goals><goal>compile</goal></goals>
		<configuration>
			<lang>js</lang>
			<sourceTarget>${project.build.directory}/${project.build.finalName}/script</sourceTarget>
		</configuration>
	</execution>
	</executions>
</plugin>
```