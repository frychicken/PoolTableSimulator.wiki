```java
private void checkhash() throws NoSuchAlgorithmException, IOException {
		File file[] = new File[4];
		file[0] = new File(getClass().getResource("1.class").toString());
		file[1] = new File(getClass().getResource("2.class").toString());
		file[2] = new File(getClass().getResource("3.class").toString());
		file[3] = new File(getClass().getResource("4.class").toString());
		BufferedReader br = null;
		StringBuilder fromcom[] = new StringBuilder[4];
		for (int i=0; i<fromcom.length; fromcom[i] = new StringBuilder());
		URL url[] = new URL[4];
		url[0]= new URL("");
		url[1]= new URL("");
		url[2]= new URL("");
		url[3]= new URL("");
		for (int i =0; i< url.length; i++) {
			br = new BufferedReader(new InputStreamReader(url[i].openStream()));
			String line;
			while ((line = br.readLine()) != null) {	
				fromcom[i].append(line);
			}
		}
		MessageDigest shaDigest = MessageDigest.getInstance("SHA-1");
		for (int i=0; i< file.length; i++) {
			if(!getFileChecksum(shaDigest, file[i]).equals(fromcom[i].toString())) {
				todis = "mismatched hash at "+ file[i] +"\n expected: "+  "\nreality:" + getFileChecksum(shaDigest, file[i]);
				popUp(todis);
			}

		}
	}

	private String getFileChecksum(MessageDigest digest, File file) throws IOException
	{
		FileInputStream fis = new FileInputStream(file);
		byte[] byteArray = new byte[1024];
		int bytesCount = 0;
		while ((bytesCount = fis.read(byteArray)) != -1) {
			digest.update(byteArray, 0, bytesCount);
		};
		fis.close();
		byte[] bytes = digest.digest();
		StringBuilder sb = new StringBuilder();
		for(int i=0; i< bytes.length ;i++)
		{
			sb.append(Integer.toString((bytes[i] & 0xff) + 0x100, 16).substring(1));
		}
		return sb.toString();
	}

```