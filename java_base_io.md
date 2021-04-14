java io：
按照数据单位分：字节流、字符流；
按照功能分：节点流、处理流；
输入、输出：
   以程序位中心，将外部的数据（文件、音频、视频、图片）读取到程序内存中，称之为输入，需要使用输入流；
   以程序位中心，将内存中的数据写入到磁盘、网络远程地址、其他程序，称之为输出，需要使用输出流；
**字节流**
InputStream:字节输入流
OutputStream:字节输出流
这两个类是字节流的抽象父类，所有字节流的子类命名都遵循xxxInputStream xxxOutputStream;
字节输入流常用的子类：FileInputStream
构造器：  FileInputStream(String filePath)  FileInputStream(File filePath) 其中filePath必须是真实存在的文件路径，若不存在则抛出异常；
读取内容的方法： int read();一次读取一个字节的数据，返回-1则说明读取完毕；
                int read(bytes) ;将数据读取到字节数组中，返回实际读到的字节数；
                
字节输出流常用的子类：FileOutputStream
构造器：  FileOutputStream(String filePath)  FileOutputStream(File filePath) 其中filePath表示的文件若不存在则自动创建该文件；
         FileOutputStream(File filePath, boolean append) ;append默认为false表示每次写入为覆盖，若true则表示每次写入为追加；
读取内容的方法： void write(byte);一次写入一个字节的数据；
                void write(bytes, 0, len) ;将字节数组中的数据从下标为0开始，写入len个；
最后比较重要的就是：流使用完毕，一定要关闭流，释放资源；

**字符流**
Reader:字符输入流
Writer:字符输出流
这两个类是字节流的抽象父类，所有字节流的子类命名都遵循xxxReader xxxWriter;
字符输入流常用的子类：FileReader
构造器：  FileReader(String filePath)  FileReader(File filePath) 其中filePath必须是真实存在的文件路径，若不存在则抛出异常；
读取内容的方法： int read();一次读取一个字符的数据，返回-1则说明读取完毕；
                int read(chs) ;将数据读取到字符数组中，返回实际读到的字节数；
                
字符输出流常用的子类：FileWriter
构造器：  FileWriter(String filePath)  FileWriter(File filePath) 其中filePath表示的文件若不存在则自动创建该文件；
         FileWriter(File filePath, boolean append) ;append默认为false表示每次写入为覆盖，若true则表示每次写入为追加；
读取内容的方法： void write(ch);一次写入一个字符的数据；
                void write(chs, 0, len) ;将字符数组中的数据从下标为0开始，写入len个；
最后比较重要的就是：流使用完毕，一定要关闭流，释放资源；