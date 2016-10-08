### Usage Examples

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

### Maven

Fancy developers might want code compilation to be part of the build. Here follows a Maven plugin configuration example.

```xml
<plugins>
	<plugin>
		<groupId>org.codehaus.mojo</groupId>
		<artifactId>exec-maven-plugin</artifactId>
		<version>1.4.0</version>
		<executions>
			<execution>
				<id>compile-colfer-java</id>
				<phase>generate-sources</phase>
				<goals>
					<goal>exec</goal>
				</goals>
				<configuration>
					<executable>colf</executable>
					<arguments>
						<argument>-b=${project.build.directory}/generated-sources/colfer</argument>
						<argument>-p=com/example</argument>
						<argument>java</argument>
						<argument>${project.basedir}/src/main/colfer/my.colf</argument>
						<argument>${project.basedir}/src/main/colfer/another.colf</argument>
					</arguments>
				</configuration>
			</execution>
			<execution>
				<id>compile-colfer-ecmascript</id>
				<phase>compile</phase>
				<goals>
					<goal>exec</goal>
				</goals>
				<configuration>
					<executable>colf</executable>
					<arguments>
						<!-- JavaScript in js directory WAR package -->
						<argument>-b=${project.build.directory}/${project.build.finalName}/js</argument>
						<argument>ecmascript</argument>
						<argument>${project.basedir}/src/main/colfer/my.colf</argument>
					</arguments>
				</configuration>
			</execution>
		</executions>
	</plugin>
	<plugin>
		<groupId>org.codehaus.mojo</groupId>
		<artifactId>build-helper-maven-plugin</artifactId>
		<version>1.10</version>
		<executions>
			<execution>
				<id>add-colfer-sources</id>
				<phase>generate-sources</phase>
				<goals>
					<goal>add-source</goal>
				</goals>
				<configuration>
					<sources>
						<source>${project.build.directory}/generated-sources/colfer</source>
					</sources>
				</configuration>
			</execution>
		</executions>
	</plugin>
</plugins>
```