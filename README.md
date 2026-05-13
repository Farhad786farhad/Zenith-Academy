export default function ZenithERP() {
  const stats = [
    { title: 'Total Students', value: '320' },
    { title: 'Teachers', value: '18' },
    { title: 'Attendance', value: '92%' },
    { title: 'Pending Fees', value: '₹45,000' },
  ];

  const students = [
    {
      id: 'ZA001',
      name: 'Rahim Ali',
      class: 'Class 8',
      attendance: '95%',
      fees: 'Paid',
    },
    {
      id: 'ZA002',
      name: 'Riya Das',
      class: 'Class 7',
      attendance: '90%',
      fees: 'Pending',
    },
    {
      id: 'ZA003',
      name: 'Aman Khan',
      class: 'Class 6',
      attendance: '88%',
      fees: 'Paid',
    },
  ];

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <div className="max-w-7xl mx-auto">
        <div className="bg-blue-700 text-white rounded-3xl p-8 shadow-xl mb-8">
          <h1 className="text-4xl font-bold">Zenith ERP</h1>
          <p className="mt-2 text-lg">
            Complete School Management System for Zenith Academy
          </p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
          {stats.map((item, index) => (
            <div
              key={index}
              className="bg-white rounded-2xl p-6 shadow-md"
            >
              <h2 className="text-gray-600 text-lg">{item.title}</h2>
              <p className="text-3xl font-bold mt-2">{item.value}</p>
            </div>
          ))}
        </div>

        <div className="grid grid-cols-1 lg:grid-cols-4 gap-6">
          <div className="bg-white rounded-2xl shadow-md p-6 lg:col-span-1">
            <h2 className="text-2xl font-bold mb-4">Menu</h2>

            <ul className="space-y-3">
              <li className="bg-blue-100 p-3 rounded-xl">Dashboard</li>
              <li className="hover:bg-gray-100 p-3 rounded-xl cursor-pointer">
                Students
              </li>
              <li className="hover:bg-gray-100 p-3 rounded-xl cursor-pointer">
                Teachers
              </li>
              <li className="hover:bg-gray-100 p-3 rounded-xl cursor-pointer">
                Attendance
              </li>
              <li className="hover:bg-gray-100 p-3 rounded-xl cursor-pointer">
                Fees
              </li>
              <li className="hover:bg-gray-100 p-3 rounded-xl cursor-pointer">
                Exams
              </li>
              <li className="hover:bg-gray-100 p-3 rounded-xl cursor-pointer">
                Homework
              </li>
              <li className="hover:bg-gray-100 p-3 rounded-xl cursor-pointer">
                Notices
              </li>
              <li className="hover:bg-gray-100 p-3 rounded-xl cursor-pointer">
                Reports
              </li>
              <li className="hover:bg-gray-100 p-3 rounded-xl cursor-pointer">
                Settings
              </li>
            </ul>
          </div>

          <div className="lg:col-span-3 space-y-6">
            <div className="bg-white rounded-2xl shadow-md p-6">
              <div className="flex justify-between items-center mb-4">
                <h2 className="text-2xl font-bold">Student Management</h2>
                <button className="bg-blue-700 text-white px-4 py-2 rounded-xl">
                  Add Student
                </button>
              </div>

              <div className="overflow-x-auto">
                <table className="w-full border-collapse">
                  <thead>
                    <tr className="bg-gray-100 text-left">
                      <th className="p-3">ID</th>
                      <th className="p-3">Name</th>
                      <th className="p-3">Class</th>
                      <th className="p-3">Attendance</th>
                      <th className="p-3">Fees</th>
                    </tr>
                  </thead>

                  <tbody>
                    {students.map((student, index) => (
                      <tr
                        key={index}
                        className="border-b hover:bg-gray-50"
                      >
                        <td className="p-3">{student.id}</td>
                        <td className="p-3">{student.name}</td>
                        <td className="p-3">{student.class}</td>
                        <td className="p-3">{student.attendance}</td>
                        <td className="p-3">{student.fees}</td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </div>

            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div className="bg-white rounded-2xl shadow-md p-6">
                <h2 className="text-2xl font-bold mb-4">Today's Notices</h2>

                <ul className="space-y-3">
                  <li className="bg-gray-100 p-3 rounded-xl">
                    Parent meeting on Saturday.
                  </li>
                  <li className="bg-gray-100 p-3 rounded-xl">
                    Sports practice from 3 PM.
                  </li>
                  <li className="bg-gray-100 p-3 rounded-xl">
                    Monthly test starts next week.
                  </li>
                </ul>
              </div>

              <div className="bg-white rounded-2xl shadow-md p-6">
                <h2 className="text-2xl font-bold mb-4">Quick Actions</h2>

                <div className="grid grid-cols-2 gap-4">
                  <button className="bg-green-600 text-white p-4 rounded-2xl">
                    Mark Attendance
                  </button>

                  <button className="bg-purple-600 text-white p-4 rounded-2xl">
                    Collect Fees
                  </button>

                  <button className="bg-orange-500 text-white p-4 rounded-2xl">
                    Add Homework
                  </button>

                  <button className="bg-red-500 text-white p-4 rounded-2xl">
                    Create Notice
                  </button>
                </div>
              </div>
            </div>

            <div className="bg-white rounded-2xl shadow-md p-6">
              <h2 className="text-2xl font-bold mb-4">
                Examination Overview
              </h2>

              <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
                <div className="bg-blue-100 p-4 rounded-2xl">
                  <h3 className="font-semibold">Class 6</h3>
                  <p>Average Result: 78%</p>
                </div>

                <div className="bg-green-100 p-4 rounded-2xl">
                  <h3 className="font-semibold">Class 7</h3>
                  <p>Average Result: 82%</p>
                </div>

                <div className="bg-yellow-100 p-4 rounded-2xl">
                  <h3 className="font-semibold">Class 8</h3>
                  <p>Average Result: 75%</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
}
