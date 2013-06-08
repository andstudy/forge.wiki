* [문제보기](http://www.programming-challenges.com/pg.php?page=downloadproblem&probid=110401&format=html)
* [4장 Summit Pages](http://www.programming-challenges.com/pg.php?page=studenthome&threshold=0&perpage=8&pagenum=3&orderby=10)

## 해답

* 당연히 Solved

        /* @BEGIN_OF_SOURCE_CODE */
        
        /* @JUDGE_ID: hoimann 10041 C "median of numbers" */
        
        /* $Id$ */
        
        #include <stdio.h>
        
        #define MAX_N 500
        
        void main(void)
        {
        	int a[MAX_N];
        	int num_cases, n;
        	int left, right, i, j, pivot, temp, sum_dist;
        
        	scanf("%d", &num_cases);
        	while (num_cases-- > 0) {
        		scanf("%d", &n);
        		for (i=0 ; i<n ; i++)
        			scanf("%d", &(a[i]));
        
        		left = 0;
        		right = n - 1;
        		do {
        			pivot = a[left];
        			i = left;
        			j = right;
        			while (i <= j) {
        				while (i <= right && a[i] <= pivot)
        					i++;
        				while (j > left && a[j] >= pivot)
        					j--;
        				if (i < j) {
        					temp = a[i];
        					a[i] = a[j];
        					a[j] = temp;
        				}
        			}
        			a[left] = a[j];
        			a[j] = pivot;
        			if (j < n/2)
        				left = j + 1;
        			else
        				right = j - 1;
        		} while (j != n/2);
        		sum_dist = 0;
        		for (i=0 ; i<j ; i++)
        			sum_dist += (pivot - a[i]);
        		for (i=j+1 ; i<n ; i++)
        			sum_dist += (a[i] - pivot);
        		printf("%d\n", sum_dist);
        	}
        }
        
        /* @END_OF_SOURCE_CODE */


## soomong

* vito 가 원하는 지점을 찾지 않고 단순히 각 친척집들의 거리만을 계산해서 합했었네요. --
* 다시 수정했습니다.

* VitoMain

        import java.io.*;
        import java.util.ArrayList;
        import java.util.Collections;
        
        
        class VitoMain {
        	
        	public static void main(String args[])
        	{
        		VitoMain vito = new VitoMain();
        		
        		vito.run();
        	}
        	
        	public void run()
        	{
        		int testCase = Integer.parseInt(readLine());
        		String printResult = "";
        		
        		if( testCase <= 0 || testCase >= 500)
        			return;
        		
        		while(testCase != 0)
        		{			
        			printResult += "" + sumDistance(readLine()) + "\n";
        
        			testCase--;
        		}
        		
        		System.out.println(printResult);
        	}
        
        	/* sort 후 중간지점을 vito point 로 */
        	public int sumDistance(String in) 
        	{
        		ArrayList<Integer> famList = new ArrayList<Integer>();
        		String[] data = in.split(" ");
        			
        		for(int i=1; i< data.length ; i++)
        		{
        			famList.add(Integer.parseInt(data[i]));
        		}
        		
        		Collections.sort(famList);
        		
        		
        		int result=0;
        		
        		for(int i=0; i< famList.size(); i++)
        		{
        			result += Math.abs(famList.get(Integer.parseInt(data[0])/2) - famList.get(i));
        		}
        		
        		return result;
        	}
        
        	public String readLine()
        	{
        		String data = null;
        		
        		try
        		{
        			BufferedReader is = new BufferedReader(new InputStreamReader(System.in));
        			data = is.readLine();
        		}
        		catch(IOException e)
        		{
        			System.out.println("IOException " +e);
        		}
        		
        		return data;		
        	}
        	
        }

* Junit

        import junit.framework.TestCase;
        
        
        public class VitoMainTest extends TestCase {
        
        	VitoMain vito = new VitoMain();
        	
        	public void testAddVitoFam()
        	{
        		assertEquals("1",2,vito.sumDistance("2 2 4"));
        		assertEquals("1",4,vito.sumDistance("3 2 4 6"));
        		assertEquals("1",3,vito.sumDistance("2 5 2"));
        		assertEquals("1",5,vito.sumDistance("4 4 2 3 6"));
        		assertEquals("1",100,vito.sumDistance("5 2 3 4 5 100"));
        	}
        
        }

## itmentor

### C++

* 결과는 wrong answer...
  * 여러 케이스 입력시 한 케이스 입력 후 바로 답이 나와야 합니다.
  * 현재 상태는 모든 케이스 입력 후 모든 답이 한번에 출력 되네요.
  * 입력값에 50이상의 숫자가 들어가면 RTE가 발생하네요. 문제에 명시된 Input의 범위도 고려하셔야 합니다.
* 정렬안하고 루프로 돌려서 했습니다 O(N^2)
* 위의 문제를 모두 고쳤습니다. 역시 성능은 안나오는군요 ㅋㅋㅋ
   * 친척이 살지 않는 곳을 검사하지 않으니 성능이 좋아지기는 하는데 좀 찝찝합니다.. 

        /* @JUDGE_ID:itmentor 110401 C "test" */
        
        /* @BEGIN_OF_SOURCE_CODE */
        
        #ifdef _UNIT_TEST_
        	#include <UnitTest++.h>
        	#include <TestReporterStdout.h>
        #endif
        
        #include <iostream>
        #include <vector>
        #include <cmath>
        #include <string>
        #include <strstream>
        #include <sstream>
        
        using namespace std;
        
        class Map
        {
        protected:
        	vector<int> _position;
        	const int MAP_SIZE;
        
        public:
        	Map() : MAP_SIZE(30000)
        	{
        		this->clear();
        	}
        
        	void reside(int index)
        	{
        		_position[index - 1]++;
        	}
        
        	const int& operator[](int index)
        	{
        		return _position[index - 1];
        	}
        
        	void clear()
        	{
        		_position.clear();
        		_position.resize(MAP_SIZE);
        	}
        
        	int length()
        	{
        		int beg = this->getFirstAddress() - 1;
        		int end = this->getLastAddress() - 1;
        
        		//모든 번지에 모든 사람이 살고 있을 경우 거리의 최소값
        		int minDistance = (MAP_SIZE + 1) * MAP_SIZE / 2; 
        
        		for(int i = beg ; i <= end ; i++)
        		{
        			int distance = 0;
        			if( _position[i] != 0 )
        			{
        				for(int k = beg ; k <= end ; k++)
        				{
        					if( _position[k] > 0 )
        						distance += _position[k] * abs(i-k);
        				}
        
        				if( distance != 0 && minDistance > distance )
        					minDistance = distance;
        			}
        		}
        
        		return minDistance;
        	}
        
        	int getFirstAddress()
        	{
        		for(int i = 0 ; i < MAP_SIZE ; i++)
        		{
        			if( _position[i] > 0 )
        				return i+1;
        		}
        		return 0;
        	}
        
        	int getLastAddress()
        	{
        		for(int i = MAP_SIZE - 1 ; i >= 0 ; i--)
        		{
        			if( _position[i] > 0 )
        				return i+1;
        		}
        		return 0;
        	}
        };
        
        int main()
        {
        #ifdef _UNIT_TEST_
            UnitTest::RunAllTests();
        #endif
        
        	int count = 0;
        
        	cin >> count;
        	cin.ignore();
        
        	Map m;
        
        	for(int i = 0 ; i < count ; i++)
        	{
        		char ln[256];
        		cin.getline(ln,256);
        
        		stringstream sout;
        		sout << std::string(ln);
        
        		int addrCount = 0;
        		sout >> addrCount;
        
        		for(int k = 0; k < addrCount ; k++)
        		{
        			int addr;
        			sout >> addr;
        			m.reside(addr);
        		}
        		cout << m.length() << endl;
        		m.clear();
        	}
        
        	return 0;
        }
        
        #ifdef _UNIT_TEST_
        TEST(basicIO)
        {
        	Map m;
        	m.reside(4);
        	CHECK_EQUAL(m[4],1);
        }
        
        TEST(getFirstAddress)
        {
        	Map m;
        	CHECK_EQUAL(m.getFirstAddress(), 0);
        	
        	m.reside(30);
        	CHECK_EQUAL(m.getFirstAddress(), 30);
        	
        	m.reside(50);
        	CHECK_EQUAL(m.getLastAddress(), 50);
        }
        TEST(distance)
        {
        	Map m;
        	m.reside(2);
        	m.reside(4);
        	int l = m.length();
        	CHECK_EQUAL(l, 2);
        	m.reside(6);
        	l = m.length();
        	CHECK_EQUAL(l, 4);
        }
        
        TEST(distance2)
        {
        	Map m;
        	m.reside(2);
        	m.reside(3);
        	int l = m.length();
        	CHECK_EQUAL(l, 1);
        }
        
        TEST(distance3)
        {
        	Map m;
        	m.reside(13);
        	m.reside(17);
        	m.reside(17);
        	m.reside(19);
        	m.reside(22);
        	m.reside(22);
        	m.reside(55);
        	m.reside(100);
        	m.reside(101);
        	m.reside(22);
        	m.reside(22);
        	m.reside(23);
        	m.reside(23);
        	m.reside(24);
        	m.reside(100);
        	m.reside(101);
        
        	int l = m.length();
        	CHECK_EQUAL( l, 373 );
        }
        #endif
        
        /* @END_OF_SOURCE_CODE */

## ParkPD

* 계속 wrong answer 가 뜨네요.
* 어떤 테스트 케이스를 놓치고 있는지 모르겠습니다. :(
  * 정말 모르겠네요. 대략 난감.
  * 굳이 찾는다면 문제 요건에 어긋나는 음수 주소에 살때... 
  * 입력값이 양수를 보장해 주는 거 아니었나요?
    * 입력값 양수 보장해 주는게 맞습니다. 근데 해답은 음수도 처리하더군요.
    * 그래서 굳이 찾는다면... 이라고 했습니다. 왜 wrong answer 인지 모르겠네요.
    * 30000 이상 값도 예외인데 잘 처리하니깐요. 친척의 수가 500개 넘게 입력될때는 테스트 못 해봤어요.
 * 16 13 17 17 19 22 22 55 100 101 22 22 23 23 24 100 101 이 경우에 정확하지 않은 답이 나오네요. 정답은 373 입니다. 
   * 출처 : http://acm.uva.es/board/viewtopic.php?t=5483&highlight=10041&sid=ae5ee2263a7d8149b059637faec84753
 * 과연 버그가 있었네요. 흐... * 정희종

        /* @JUDGE_ID:parkpd 110401 Cpp "test" */
        
        /* @BEGIN_OF_SOURCE_CODE */
        
        #include <iostream>
        #include <vector>
        #include <set>
        #include <string>
        #include <strstream>
        #include <algorithm>
        #include <map>
        
        //#define _UNIT_TEST
        
        using namespace std;
        
        namespace ATUtil
        {
        
        bool IsInRange(int value, int from, int to)
        {
        	return (from <= value) && (value <= to);
        }
        
        int ConvertToIndex(char c)
        {
        	if ('a' <= c && c <= 'z')
        	{
        		return c - 'a';
        	}
        	else
        	{
        		return -1;
        	}
        }
        
        char ConvertToChar(int i)
        {
        	return (char)i + 'a';
        }
        
        typedef map<int, int> IntDB;
        typedef vector<int> Ints;
        
        };
        
        using namespace ATUtil;
        
        #ifdef _UNIT_TEST
        
        #include "../UnitTest++/src/UnitTest++.h"
        
        int main()
        {
        	UnitTest::RunAllTests();
        
        	char temp;
        	cin >> temp;
        
        	return 0;
        }
        
        #endif
        
        // code implement
        
        namespace ATCode
        {
        
        class CSolver
        {
        public:
        	unsigned int GetDistanceSumFromPos(int i);
        	unsigned int FindOptimalPos();
        	unsigned int _FindOptimalPos(int from, int to);
        
        	void Insert(int num);
        
        	template<typename InputIterator>
        	void Inserts(InputIterator beg, InputIterator end);
        
        	template<typename InputIterator>
        	static unsigned int GetSolution(InputIterator beg, InputIterator end);
        
        	IntDB m_FamilyStreetDB;
        };
        
        unsigned int CSolver::GetDistanceSumFromPos(int i)
        {
        	unsigned int sum = 0;
        	IntDB::iterator it = m_FamilyStreetDB.begin();
        	for (; it != m_FamilyStreetDB.end(); ++it)
        	{
        		int addr = it->first;
        		int nums = it->second;
        		sum += (abs(i - addr) * nums);
        	}
        
        	return sum;
        }
        
        unsigned int CSolver::FindOptimalPos()
        {
        	IntDB::iterator from = m_FamilyStreetDB.begin();
        	IntDB::reverse_iterator to = m_FamilyStreetDB.rbegin();
        
        	return _FindOptimalPos(from->first, to->first);
        }
        
        unsigned int CSolver::_FindOptimalPos(int from, int to)
        {	
        	int fromV = GetDistanceSumFromPos(from);
        	int toV = GetDistanceSumFromPos(to);
        	int mid = (to + from) / 2;
        
        	if (from == mid)		// 결정의 시간
        	{
        		return min(fromV, toV);
        	}
        
        	if (fromV < toV)
        	{
        		return _FindOptimalPos(from, mid);
        	}
        	else if (toV < fromV)
        	{
        		return _FindOptimalPos(mid, to);
        	}
        	else
        	{
        		return min(_FindOptimalPos(from, mid), _FindOptimalPos(mid, to));
        	}
        }
        
        void CSolver::Insert(int num)
        {
        	m_FamilyStreetDB[num]++;
        }
        
        template<typename InputIterator>
        void CSolver::Inserts(InputIterator beg, InputIterator end)
        {
        	for (InputIterator it = beg; it != end; ++it)
        	{
        		m_FamilyStreetDB[*it]++;
        	}
        }
        
        template<typename InputIterator>
        unsigned int CSolver::GetSolution(InputIterator beg, InputIterator end)
        {
        	CSolver s;
        	s.Inserts(beg, end);
        	return s.FindOptimalPos();
        }
        
        class CConsole
        {
        public:
        	static void ConsoleTest(istream& input, ostream& output);
        };
        
        void CConsole::ConsoleTest(istream& input, ostream& output)
        {
        	//ostrstream tempOutput;
        
        	int testCount = 0;
        	input >> testCount;
        
        	int relatives = 0;
        	int streetNumber = 0;
        
        	for (int i = 0; i < testCount; ++i)
        	{
        		input >> relatives;
        
        		CSolver s;
        
        		for (int j = 0; j < relatives; ++j)
        		{
        			input >> streetNumber;
        			s.Insert(streetNumber);
        		}
        
        		//tempOutput << s.FindOptimalPos() << std::endl;
        		output << s.FindOptimalPos() << std::endl;
        	}
        
        	//tempOutput << std::ends;
        
        	//output << tempOutput.str();
        };
        
        }
        
        using namespace ATCode;
        
        #ifndef _UNIT_TEST
        
        int main()
        {
        	CConsole::ConsoleTest(cin, cout);
        
        	return 0;
        }
        
        #else
        
        // tests
        
        TEST(FindOptimalPos)
        {
        	int inputs[] = {2};
        	CHECK_EQUAL(0, CSolver::GetSolution(&inputs[0], &inputs[1]));
        }
        
        TEST(FindOptimalPos1)
        {
        	int inputs[] = {2, 4, 6};
        	CHECK_EQUAL(4, CSolver::GetSolution(&inputs[0], &inputs[3]));
        }
        
        TEST(FindOptimalPos2)
        {
        	// 가족이 같은 주소에 둘 이상 사는 경우.
        	int inputs[] = {2, 2, 10};
        	CHECK_EQUAL(8, CSolver::GetSolution(&inputs[0], &inputs[3]));	// 위치는 2
        }
        
        TEST(FindOptimalPos3)
        {
        	int inputs[] = {2, 4};
        	CHECK_EQUAL(2, CSolver::GetSolution(&inputs[0], &inputs[2]));
        }
        
        TEST(FindOptimalPos4)
        {
        	int inputs[] = {5, 2};
        	CHECK_EQUAL(3, CSolver::GetSolution(&inputs[0], &inputs[2]));
        }
        
        TEST(FindOptimalPos5)
        {
        	int inputs[] = {4, 2, 3, 6};
        	CHECK_EQUAL(5, CSolver::GetSolution(&inputs[0], &inputs[4]));
        }
        
        TEST(FindOptimalPos6)
        {
        	int inputs[] = {2, 3, 4, 5, 100};
        	CHECK_EQUAL(100, CSolver::GetSolution(&inputs[0], &inputs[5]));
        }
        
        TEST_FIXTURE(CSolver, GetDistanceSumFromPos)
        {
        	int inputs[] = {2, 6, 8};
        	Inserts(&inputs[0], &inputs[3]);
        	CHECK_EQUAL(6, FindOptimalPos());
        
        	CHECK_EQUAL(10, GetDistanceSumFromPos(2));
        	CHECK_EQUAL(9, GetDistanceSumFromPos(3));
        	CHECK_EQUAL(8, GetDistanceSumFromPos(4));
        	CHECK_EQUAL(7, GetDistanceSumFromPos(5));
        	CHECK_EQUAL(6, GetDistanceSumFromPos(6));
        	CHECK_EQUAL(7, GetDistanceSumFromPos(7));
        	CHECK_EQUAL(8, GetDistanceSumFromPos(8));
        }
        
        TEST(ConsoleTest)
        {
        	stringstream input;
        	stringstream output;
        
        	input << "2\n2 2 4\n3 2 4 6\n";
        	CConsole::ConsoleTest(input, output);
        	CHECK_EQUAL("2\n4\n", output.str());
        }
        
        #endif
        
        /* @END_OF_SOURCE_CODE */


## 폭풍언덕

### VitosFamily.java

         import java.io.BufferedReader;
         import java.io.InputStreamReader;
         import java.io.IOException;
         
         public class VitosFamily
         {
         	public static void main(String[] args) throws IOException
         	{
         		int n = readLineInt();
         		
         		// variable setting 
         		Vito[] vitoArray = new Vito[n];
         		int[] distanceArray = new int[n];
         		
         		// read input data 
         		for (int i=0; i<n; i++)
         		{
         			String record = readLineString();
         			Vito vito = new Vito(record);
         			vitoArray[i] = vito;
         		}
         		
         		// get distance 
         		for (int i=0; i<n; i++)
         		{
         			int midAddress = vitoArray[i].getMiddleAddress();
         			int distance = vitoArray[i].getTotalDistanceFrom(midAddress);
         			distanceArray[i] = distance;
         		}
         		
         		// print distance
         		for (int i=0; i<n; i++)
         		{
         			System.out.println(distanceArray[i]);
         		}
         		
         	}
         	
         	public static int readLineInt() throws IOException
         	{
         		BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
         		String line = reader.readLine();
         		int size = Integer.parseInt(line);
         		
         		return size;
         	}
         	
         	public static String readLineString() throws IOException
         	{
         		BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
         		String line = reader.readLine();
         		
         		return line;
         	}
         }

### Vito.java

        import java.util.Arrays;
        import java.lang.Math;
        
        public class Vito
        {
        	private int[] addressArray;
        	private int length;
        	
        	Vito(String record)
        	{
        		String[] token = record.split(" ");
        		
        		length = Integer.parseInt(token[0]);
        		if (length != token.length-1)
        		{
        			System.out.println("Error: Invalid Record");
        			return;
        		}
        		
        		addressArray = new int[length];
        		
        		// read data
        		for (int i=0; i<length; i++)
        		{
        			addressArray[i] = Integer.parseInt(token[i+1]);
        		}
        	}
        	
        	public int size()
        	{
        		return length;
        	}
        	
        	public String toString()
        	{
        		String msg="{";
        		
        		for (int i=0; i<length; i++)
        		{
        			msg += " (" + addressArray[i] + ") ";
        		}
        		
        		msg += "}";
        		
        		return msg;
        	}
        	
        	public int getMiddleAddress()
        	{
        		Arrays.sort(addressArray);
        		
        		int index = (length-1)/2;	
        		
        		return addressArray[index];
        	}
        	
        	public int getTotalDistanceFrom(int add)
        	{
        		int totalDistance = 0;
        		
        		for (int i=0; i<length; i++)
        		{
        			totalDistance += Math.abs(add - addressArray[i]);
        		}
        		
        		return totalDistance;
        	}
        }


### VitoTest.java

        import junit.framework.TestCase;
        import kr.re.etri.algorithm.Vito;
        
        public class VitoTest extends TestCase
        {
        	Vito vito;
        		
        	public VitoTest(String name)
        	{
        		super(name);
        	}
        	
        	public void testSize()
        	{
        		String record = "2 3 2";
        		vito = new Vito(record);
        		assertEquals(2, vito.size());
        	}
        	
        	public void testGetMiddleAddress()
        	{
        		String record = "2 3 2";
        		vito = new Vito(record);
        		assertEquals(2, vito.getMiddleAddress());
        		
        		record = "4 2 3 4 5";
        		vito = new Vito(record);
        		assertEquals(3, vito.getMiddleAddress());
        		
        		record = "3 2 3 4";
        		vito = new Vito(record);
        		assertEquals(3, vito.getMiddleAddress());
        		
        		record = "3 2 4 6";
        		vito = new Vito(record);
        		assertEquals(4, vito.getMiddleAddress());
        	}
        	
        	public void testGetTotalDistanceFrom()
        	{
        		String record = "2 2 3";
        		vito = new Vito(record);
        		assertEquals(1, vito.getTotalDistanceFrom(vito.getMiddleAddress()));
        		
        		record = "2 2 4";
        		vito = new Vito(record);
        		assertEquals(2, vito.getTotalDistanceFrom(vito.getMiddleAddress()));
        		
        		record = "3 2 4 6";
        		vito = new Vito(record);
        		assertEquals(4, vito.getTotalDistanceFrom(vito.getMiddleAddress()));
        
        		record = "5 2 3 4 5 100";
        		vito = new Vito(record);
        		assertEquals(100, vito.getTotalDistanceFrom(vito.getMiddleAddress()));
        	}
        }



## CynicJJ

* 입출력 처리 하지 않음
* 중간값 구한 뒤 거리 합 계산
* 수학적 증명이 필요할까?

### Vito.vb

        ' $Id: Vito.vb 91 2008-02-19 01:16:33Z 정희종 $
        
        Public Class Vito
        
        	Function GetDistanceSum(ByVal middle, ByVal addresses) As Integer
        		Dim distanceSum As Integer
        		For Each address As Integer In addresses
        			distanceSum += Math.Abs(middle - address)
        		Next
        		Return distanceSum
        	End Function
        
        	Function GetMiddle(ByVal addresses As List(Of Integer)) As Integer
        		addresses.Sort()
        		Dim middleIndex As Integer = (addresses.Count / 2)
        		Return addresses(middleIndex)
        	End Function
        
        End Class

### !ModuleTest.vb

        ' $Id: ModuleTest.vb 91 2008-02-19 01:16:33Z 정희종 $
        
        Imports Microsoft.VisualStudio.TestTools.UnitTesting
        
        Module ModuleTest
        	Private _vito As Vito = New Vito
        
        	Sub run()
        		DivideIngeterTest()
        		GetMiddleTest()
        		GetDistanceSumTest()
        		GetDistanceSumMoreTest()
        	End Sub
        
        	Sub GetDistanceSumMoreTest()
        		Dim input() As Integer = {13, 17, 17, 19, 22, 22, 55, 100, 101, 22, 22, 23, 23, 24, 100, 101}
        		Dim addresses As List(Of Integer) = New List(Of Integer)(input)
        		Dim middle As Integer = _vito.GetMiddle(addresses)
        		Assert.AreEqual(23, middle)
        		Assert.AreEqual(373, _vito.GetDistanceSum(middle, addresses))
        	End Sub
        
        	Sub GetDistanceSumTest()
        		Dim input() As Integer = {9, 1, 9, 2, 9, 3}
        		Dim addresses As List(Of Integer) = New List(Of Integer)(input)
        		Dim middle As Integer = _vito.GetMiddle(addresses)
        		Assert.AreEqual(21, _vito.GetDistanceSum(middle, addresses))
        	End Sub
        
        	Sub GetMiddleTest()
        		Dim input() As Integer = {9, 1, 9, 2, 9, 3}
        		Dim addresses As List(Of Integer) = New List(Of Integer)(input)
        		Assert.AreEqual(9, _vito.GetMiddle(addresses))
        	End Sub
        
        	Sub DivideIngeterTest()
        		' 정수를 나누면 자동으로 실수가 된다
        		Assert.AreEqual(2.5, 5 / 2)
        		' 정수로 선언해서 받으면 정수가 된다 (소수점 이하 버림)
        		Dim val As Integer = 5.5 / 2.2
        		Assert.AreEqual(2, val)
        	End Sub
        End Module


## kukuman

* 해결 방법
   * 입력 받은 집의 번지의 최대와 최소값을 구해와서 중간값으로 비토의 집의 위치 구함
   * set을 이용해서 주소 중복을 제거하고 비토의 집위와의 각 거리의 함을 구함
* 소스

        import java.io.BufferedReader;
        import java.io.IOException;
        import java.io.InputStreamReader;
        import java.util.HashSet;
        import java.util.Iterator;
        import java.util.Scanner;
        import java.util.Set;
        class Main implements Runnable{
        	public int getVitoHousePos(int [] addrs){
        		int max=Integer.MIN_VALUE ;
        		int min=Integer.MAX_VALUE;
        		for(int curVal : addrs){
        			min = Math.min(min, curVal);
        			max = Math.max(max, curVal);
        		}
        		int midPos = min +  (max-min)/2;
        		return midPos;
        	}
        
        	public int getRelativeDistance(int[] datas,int housePos) {
        		Set<Integer> set = new HashSet<Integer>();
        		for(int curInt : datas){
        			set.add(curInt);
        		}
        		
        		int sum=0;
        		Iterator<Integer> i=set.iterator();
        		while(i.hasNext()){
        			int curInt = i.next();
        			sum += Math.abs(curInt - housePos);
        		}
        		return sum;
        	}
        	
        	public static void main(String[] args) throws Exception, IOException {
        		Main main = new Main();
        		main.run();
        	}
        
        	public void run() {
        		BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
        		int cases;
        		try {
        			cases = Integer.parseInt(reader.readLine().trim());
        		
        			for(int i=0;i<cases;i++){
        				Scanner scanner = new Scanner(System.in);
        				int itemSize = scanner.nextInt();
        				int [] datas = new int[itemSize];
        				for(int j=0;j<itemSize;j++){
        					datas[j] = scanner.nextInt();
        				}
        				
        				int housePos = getVitoHousePos(datas);
        				int result = getRelativeDistance(datas, housePos);
        				System.out.println(result);
        			}
        		} catch (NumberFormatException e) {
        			e.printStackTrace();
        		} catch (IOException e) {
        			e.printStackTrace();
        		}
        	}
        }

* TestCase

        import static org.junit.Assert.*;
        
        import org.junit.Test;
        
        
        public class MainTest extends Main{
        	private int [] test1 = {2,4};
        	private int [] test2 = {2,4,6};
        	private int [] test3 = {2,3,2};
        	@Test
        	public void testGetVitoHouse(){
        		Main main = new Main();
        		assertEquals(3, main.getVitoHousePos(test1));
        		assertEquals(4, main.getVitoHousePos(test2));
        		assertEquals(2, main.getVitoHousePos(test3));
        	}
        	
        	public void testGetRelativeDistance(){
        		Main main = new Main();
        		assertEquals(2, main.getRelativeDistance(test1,main.getVitoHousePos(test1)));
        		assertEquals(4, main.getRelativeDistance(test2,main.getVitoHousePos(test2)));
        		assertEquals(1, main.getRelativeDistance(test3,main.getVitoHousePos(test3)));
        	}
        }

## Mastojun

* 테스트 코드는 어떻게 적용하는지 아직 모르겠어요 @_@)

        #include <vector>
        #include <algorithm>
        #define abs(x) ((x)>0?(x):-(x))
        using namespace std;
        
        int main()
        {
        	int TestCase;
        	
        	scanf("%d", &TestCase);
        
        	while( TestCase-- )
        	{
        		int family;
        		vector<int> arrayFamily;
        
        		scanf("%d", &family);
        
        		int temp;
        
        		for(int i = 0; i < family; i++ )
        		{
        			scanf("%d", &temp);
        			arrayFamily.push_back(temp);
        		}
        
        		sort(arrayFamily.begin(), arrayFamily.end());
        		temp = arrayFamily[arrayFamily.size()/2];
        
        		int result = 0;
        
        		for(int i = 0; i < arrayFamily.size(); i++ )
        		{
        			result += abs(temp - arrayFamily[i]);
        		}
        
        		printf("%d\n", result);
        
        		
        	}
        
        	return 0;
        }


## Outbreak

### 문제 요약

* Median 이 최적해인가?

### 문제 해결

* 절대값 함수의 최소값이 Median 인가?
* Median 없이 O(n)해법

### Median 을 최적해로 본 이유

* 이 문제에서 거리를 구하는 공식이 Dij= |Si-Sj|.  였다.
* 즉 1 3 5 7 9 가 있을 때, 각 원소와의 차이의 합이 최소값을 수식으로 나타내면 다음과 같다.

        |1-m| + |3-m| + |5-m| + |7-m| + |9-m| = 최소값 
 
* 즉, "절대값 + 절대값 + 절대값 + 절대값 + 절대값 = 최소값" 과 같다.
* 절대값 합의 최소 값을 구하기 위해서는 순서대로 놓였을 때 중간 원소가 0이 되는 값이므로,
 
* 이 경우에는 |5-m| 이 0 이되는 경우 일 것이다.
 
        < 추가 증명 시도 >
        위 식을 풀면,
            (m-1) + (m-3) + (7-m) + (9-m) = m에 상관없이 상수만으로 답이 나옴!!
        
           즉, median 을 중심으로 좌우의 개수가 같다면 m 은 다 지워지므로 최소값 상수C 되는 것이고, 
           좌우의 개수가 다르다면,  상수C - m 이 되서 최소값이 되는 것!

### Median 없이 O(n) 시간 풀이
 
* 드디어 전체 비용 O(n) 알고리즘 
  * 키인덱싱을 이용해 입력을 정렬한다 O(n)
  * 1 3 5 7 9 가 있다고 할때. 앞에서 부터 스캔하면서 누적합을 테이블로 만들어 놓는다.
  * 위 과정을 통해 최소값을 나타내는 아이템을 찾을 있따!
  * 핵심은 스캐닝을 통해 누적합을 구해 놓는다는 것!

                  A[5] = { 1, 3, 5, 7, 9 }
        
                        .... 
        
                   // 현재까지의 누적합 배열
                   acc[5] = { 1, 4, 9, 16, 25 }
        
                    
        
                   for( int i=0; i<5; i++ )
                   {
                          // 현재 원소가 최적해라면!
                          // ( 현재 원소 * 앞선 항목개수 - 현재누적합) 
                          // + [ ( 전체누적합 - 현재누적합 ) - 남은항목개수 * 현재원소 ]
        
                          int left = A[i] * i - acc[i]; 
                          int right = ( acc[5] - acc[i] ) - (5-i) * A[i];
        
                         
                          if( left + right 가 현재까지 최소냐? )
                                  
                          .....
        
                    }

### 기타

* 열심히 가고 있습니다 ^^;; 20분 늦을것 같아여~~  

