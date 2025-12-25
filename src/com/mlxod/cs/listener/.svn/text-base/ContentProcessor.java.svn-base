package com.mlxod.cs.listener;

import static java.nio.file.StandardCopyOption.ATOMIC_MOVE;

import java.nio.file.FileSystems;
import java.nio.file.Files;
import java.nio.file.Path;

import org.apache.log4j.Logger;

import com.mlxod.cs.util.Util;

public class ContentProcessor {

	private static final Logger logger = Logger
			.getLogger(ContentProcessor.class.getName());
	private static final Logger debugLogger = Logger.getLogger("debuglog");
	private static final Logger errorLogger = Logger.getLogger("errorlog");
	

	/**
	 * @param args
	 */
	public static void main(String[] args) {
		// TODO Auto-generated method stub

	}

	private Path source = null;

	public ContentProcessor() {

	}

	public String moveFiletoNewDestination(Path afile, String dest)
			throws Exception {

		logger.debug("Method Access moveFiletoNewDestination   file   = " + afile.getFileName() );
		debugLogger.debug("Moving file...................... " + afile.getFileName()
				+ " to destination... " + dest);
		String filename = afile.getFileName().toString();
		Path target = FileSystems.getDefault().getPath(dest, filename);
		Files.move(afile, target, ATOMIC_MOVE);

		debugLogger.debug("File........................... " + afile.getFileName()
				+ " moved successfully to " + target);

		return target.toString();
	}

	public int processContentFile(Path sourceFile) throws Exception {

		this.source = sourceFile;
		int returnCode = readFile(source);
		return returnCode;

	}

	public int readFile(Path sourceFile) throws Exception {

		logger.debug("\n");
		int returnCode = 0;

		String target = moveFiletoNewDestination(sourceFile,
				Util.getInProcessDest());

		if (target == null) {
			throw new Exception("error moving processed file " + sourceFile);
		} else {
			ScriptExecutor se = new ScriptExecutor();
			returnCode = se.executeScript(target);
		}

		logger.debug(" Script execution status for script " + sourceFile + " status = " + returnCode);
		return returnCode;
	}

}
