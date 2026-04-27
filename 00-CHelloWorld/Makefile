CC = gcc-14
CFLAGS = -std=c23 -Wall -Wextra -pedantic
TARGET = hello
SRC = hello.c
OUTPUT = output.txt

$(TARGET): $(SRC)
	$(CC) $(CFLAGS) $(SRC) -o $(TARGET)

run: $(TARGET)
	./$(TARGET)

txt: $(TARGET)
	./$(TARGET) >$(OUTPUT)

clean:
	rm -f $(TARGET) $(OUTPUT)
